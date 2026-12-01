<!-- Copyright © 2018 Clement Rey <cr.rey.clement@gmail.com>. -->
<!-- Licensed under the BY-NC-SA Creative Commons 4.0 International Public License. -->

```Bash
$ go version
go version go1.10 linux/amd64
```

# Глава II: Интерфейсы

Эта глава посвящена внутреннему устройству интерфейсов Go.

В частности, мы рассмотрим:
- Как функции и методы вызываются во время выполнения.
- Как строятся интерфейсы и из чего они состоят.
- Как, когда и какой ценой работает динамическая диспетчеризация.
- Чем пустой интерфейс и другие особые случаи отличаются от остальных.
- Как работает композиция интерфейсов.
- Как и какой ценой работают утверждения типа.

По мере того как мы будем копать всё глубже и глубже, мы также затронем различные низкоуровневые вопросы, такие как некоторые детали реализации современных процессоров, а также различные техники оптимизации, используемые компилятором Go.

---

**Содержание**
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Вызовы функций и методов](#вызовы-функций-и-методов)
  - [Обзор прямых вызовов](#обзор-прямых-вызовов)
  - [Неявное разыменование](#неявное-разыменование)
- [Анатомия интерфейса](#анатомия-интерфейса)
  - [Обзор структур данных](#обзор-структур-данных)
  - [Создание интерфейса](#создание-интерфейса)
  - [Восстановление `itab` из исполняемого файла](#восстановление-itab-из-исполняемого-файла)
- [Динамическая диспетчеризация](#динамическая-диспетчеризация)
  - [Косвенный вызов метода интерфейса](#косвенный-вызов-метода-интерфейса)
  - [Накладные расходы](#накладные-расходы)
    - [Теория: краткое напоминание о современных процессорах](#теория-краткое-напоминание-о-современных-процессорах)
    - [Практика: бенчмарки](#практика-бенчмарки)
- [Особые случаи и трюки компилятора](#особые-случаи-и-трюки-компилятора)
  - [Пустой интерфейс](#пустой-интерфейс)
  - [Интерфейс, содержащий скалярный тип](#интерфейс-содержащий-скалярный-тип)
  - [Пара слов о нулевых значениях](#пара-слов-о-нулевых-значениях)
  - [Отступление о переменных нулевого размера](#отступление-о-переменных-нулевого-размера)
- [Композиция интерфейсов](#композиция-интерфейсов)
- [Утверждения](#утверждения)
  - [Утверждения типа](#утверждения-типа)
  - [Переключатели типа](#переключатели-типа)
- [Заключение](#заключение)
- [Ссылки](#ссылки)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

---

- *Эта глава предполагает, что вы знакомы с ассемблером Go ([глава I](../chapter1_assembly_primer/README.md)).*
- *Если и когда вы сталкиваетесь с вопросами, связанными с архитектурой, всегда предполагайте `linux/amd64`.*
- *Мы всегда будем работать с **включенными** оптимизациями компилятора.*
- *Цитируемый текст и/или комментарии всегда берутся из официальной документации (включая проектный документ Расса Кокса "Function Calls") и/или кодовой базы, если не указано иное.*

## Вызовы функций и методов

Как отметил Расс Кокс в своём проектном документе о вызовах функций (ссылка в конце этой главы), в Go есть..:

..4 различных вида функций..:
> - top-level func
> - method with value receiver
> - method with pointer receiver
> - func literal

- функция верхнего уровня
- метод с получателем-значением
- метод с получателем-указателем
- функциональный литерал

..и 5 различных видов вызовов:
> - direct call of top-level func (`func TopLevel(x int) {}`)
> - direct call of method with value receiver (`func (Value) M(int) {}`)
> - direct call of method with pointer receiver (`func (*Pointer) M(int) {}`)
> - indirect call of method on interface (`type Interface interface { M(int) }`)
> - indirect call of func value (`var literal = func(x int) {}`)

- прямой вызов функции верхнего уровня (`func TopLevel(x int) {}`)
- прямой вызов метода с получателем-значением (`func (Value) M(int) {}`)
- прямой вызов метода с получателем-указателем (`func (*Pointer) M(int) {}`)
- косвенный вызов метода интерфейса (`type Interface interface { M(int) }`)
- косвенный вызов функционального значения (`var literal = func(x int) {}`)

Вместе они дают 10 возможных комбинаций типов функций и вызовов:
> - direct call of top-level func /
> - direct call of method with value receiver /
> - direct call of method with pointer receiver /
> - indirect call of method on interface / containing value with value method
> - indirect call of method on interface / containing pointer with value method
> - indirect call of method on interface / containing pointer with pointer method
> - indirect call of func value / set to top-level func
> - indirect call of func value / set to value method
> - indirect call of func value / set to pointer method
> - indirect call of func value / set to func literal
>
> (A slash separates what is known at compile time from what is only found out at run time.)

- прямой вызов функции верхнего уровня /
- прямой вызов метода с получателем-значением /
- прямой вызов метода с получателем-указателем /
- косвенный вызов метода интерфейса / содержащего значение, с методом для значения
- косвенный вызов метода интерфейса / содержащего указатель, с методом для значения
- косвенный вызов метода интерфейса / содержащего указатель, с методом для указателя
- косвенный вызов функционального значения / установленного в функцию верхнего уровня
- косвенный вызов функционального значения / установленного в метод для значения
- косвенный вызов функционального значения / установленного в метод для указателя
- косвенный вызов функционального значения / установленного в функциональный литерал

(Косая черта отделяет то, что известно во время компиляции, от того, что выясняется только во время выполнения.)

Сначала мы потратим несколько минут на обзор трёх видов прямых вызовов, а затем до конца главы сосредоточимся на интерфейсах и косвенных вызовах методов.  
Мы не будем рассматривать функциональные литералы в этой главе, так как для этого сначала нужно разобраться в механике замыканий.. чем мы неизбежно займёмся в своё время.

### Обзор прямых вызовов

Рассмотрим следующий код ([direct_calls.go](./direct_calls.go)):
```Go
//go:noinline
func Add(a, b int32) int32 { return a + b }

type Adder struct{ id int32 }
//go:noinline
func (adder *Adder) AddPtr(a, b int32) int32 { return a + b }
//go:noinline
func (adder Adder) AddVal(a, b int32) int32 { return a + b }

func main() {
    Add(10, 32) // direct call of top-level function

    adder := Adder{id: 6754}
    adder.AddPtr(10, 32) // direct call of method with pointer receiver
    adder.AddVal(10, 32) // direct call of method with value receiver

    (&adder).AddVal(10, 32) // implicit dereferencing
}
```

Давайте быстро взглянем на код, сгенерированный для каждого из этих 4 вызовов.

**Прямой вызов функции верхнего уровня**

Смотрим на ассемблерный вывод для `Add(10, 32)`:
```Assembly
0x0000 TEXT	"".main(SB), $40-0
  ;; ...omitted everything but the actual function call...
  0x0021 MOVQ	$137438953482, AX
  0x002b MOVQ	AX, (SP)
  0x002f CALL	"".Add(SB)
  ;; ...omitted everything but the actual function call...
```
Мы видим, что, как мы уже знаем из главы I, это транслируется в прямой переход к глобальному символу функции в секции `.text`, при этом аргументы и возвращаемые значения хранятся во фрейме стека вызывающей стороны.  
Проще некуда.

Расс Кокс подытоживает это в своём документе так:
> Direct call of top-level func:
> A direct call of a top-level func passes all arguments on the stack, expecting results to occupy the successive stack positions.

Прямой вызов функции верхнего уровня:
Прямой вызов функции верхнего уровня передаёт все аргументы через стек, ожидая, что результаты займут последующие позиции в стеке.

**Прямой вызов метода с получателем-указателем**

Первым делом получатель инициализируется через `adder := Adder{id: 6754}`:
```Assembly
0x0034 MOVL	$6754, "".adder+28(SP)
```
*(Дополнительное пространство в нашем фрейме стека было заранее выделено в рамках пролога с указателем фрейма, который мы здесь для краткости не показываем.)*

Затем идёт собственно вызов метода `adder.AddPtr(10, 32)`:
```Assembly
0x0057 LEAQ	"".adder+28(SP), AX	;; move &adder to..
0x005c MOVQ	AX, (SP)		;; ..the top of the stack (argument #1)
0x0060 MOVQ	$137438953482, AX	;; move (32,10) to..
0x006a MOVQ	AX, 8(SP)		;; ..the top of the stack (arguments #3 & #2)
0x006f CALL	"".(*Adder).AddPtr(SB)
```

Глядя на ассемблерный вывод, мы ясно видим, что вызов метода (с получателем-значением или с получателем-указателем) почти идентичен вызову функции, с той лишь разницей, что получатель передаётся первым аргументом.  
В данном случае мы делаем это, загружая эффективный адрес (`LEAQ`) `"".adder+28(SP)` на вершину фрейма, так что аргумент #1 становится `&adder` (если вас немного смущает семантика `LEA` в сравнении с `MOV`, загляните в ссылки в конце главы).

Обратите внимание, как компилятор кодирует тип получателя и то, является ли он значением или указателем, прямо в имени символа: `"".(*Adder).AddPtr`.

> Direct call of method:
> In order to use the same generated code for both an indirect call of a func value and for a direct call, the code generated for a method (both value and pointer receivers) is chosen to have the same calling convention as a top-level function with the receiver as a leading argument.

Прямой вызов метода:
Чтобы использовать один и тот же сгенерированный код как для косвенного вызова функционального значения, так и для прямого вызова, для кода, генерируемого для метода (как с получателем-значением, так и с получателем-указателем), выбрано то же соглашение о вызовах, что и для функции верхнего уровня, с получателем в качестве первого аргумента.

**Прямой вызов метода с получателем-значением**

Как и следовало ожидать, использование получателя-значения даёт код, очень похожий на приведённый выше.  
Рассмотрим `adder.AddVal(10, 32)`:
```Assembly
0x003c MOVQ	$42949679714, AX	;; move (10,6754) to..
0x0046 MOVQ	AX, (SP)		;; ..the top of the stack (arguments #2 & #1)
0x004a MOVL	$32, 8(SP)		;; move 32 to the top of the stack (argument #3)
0x0052 CALL	"".Adder.AddVal(SB)
```

Однако, похоже, здесь происходит нечто более хитрое: сгенерированный ассемблер вообще нигде не ссылается на `"".adder+28(SP)`, хотя именно там сейчас находится наш получатель.  
Так что же здесь на самом деле происходит? Поскольку получатель является значением, и поскольку компилятор способен статически вывести это значение, он не утруждает себя копированием существующего значения из его текущего расположения (`28(SP)`): вместо этого он просто создаёт новое, идентичное значение `Adder` прямо на стеке и объединяет эту операцию с созданием второго аргумента, попутно экономя ещё одну инструкцию.

И снова обратите внимание, как имя символа метода явно указывает, что он ожидает получатель-значение.

### Неявное разыменование

Остался последний вызов, который мы ещё не рассмотрели: `(&adder).AddVal(10, 32)`.  
В этом случае мы используем переменную-указатель для вызова метода, который ожидает получатель-значение. Каким-то образом Go автомагически разыменовывает наш указатель и умудряется выполнить вызов. Как так?

То, как компилятор обрабатывает такую ситуацию, зависит от того, сбежал ли (escaped) получатель, на который указывает указатель, в кучу или нет.

**Случай A: получатель находится на стеке**

Если получатель всё ещё на стеке и его размер достаточно мал, чтобы его можно было скопировать за несколько инструкций, как в данном случае, компилятор просто копирует его значение на вершину стека, а затем выполняет простой вызов метода `"".Adder.AddVal` (т.е. того, что с получателем-значением).

Таким образом, в этой ситуации `(&adder).AddVal(10, 32)` выглядит так:
```Assembly
0x0074 MOVL	"".adder+28(SP), AX	;; move (i.e. copy) adder (note the MOV instead of a LEA) to..
0x0078 MOVL	AX, (SP)		;; ..the top of the stack (argument #1)
0x007b MOVQ	$137438953482, AX	;; move (32,10) to..
0x0085 MOVQ	AX, 4(SP)		;; ..the top of the stack (arguments #3 & #2)
0x008a CALL	"".Adder.AddVal(SB)
```

Скучно (хотя и эффективно). Перейдём к случаю B.

**Случай B: получатель находится в куче**

Если получатель сбежал в кучу, компилятору приходится идти более хитрым путём: он генерирует новый метод (на этот раз с получателем-указателем), который оборачивает `"".Adder.AddVal`, и заменяет исходный вызов `"".Adder.AddVal` (оборачиваемого) вызовом `"".(*Adder).AddVal` (обёртки).  
Единственная задача обёртки, таким образом, — убедиться, что получатель корректно разыменован перед передачей оборачиваемому методу, и что все задействованные аргументы и возвращаемые значения корректно копируются туда и обратно между вызывающей стороной и оборачиваемым методом.

(*ПРИМЕЧАНИЕ: в ассемблерном выводе такие методы-обёртки помечены как `<autogenerated>`.*)

Вот аннотированный листинг сгенерированной обёртки, который, надеюсь, немного прояснит ситуацию:
```Assembly
0x0000 TEXT	"".(*Adder).AddVal(SB), DUPOK|WRAPPER, $32-24
  ;; ...omitted preambles...

  0x0026 MOVQ	""..this+40(SP), AX ;; check whether the receiver..
  0x002b TESTQ	AX, AX		    ;; ..is nil
  0x002e JEQ	92		    ;; if it is, jump to 0x005c (panic)

  0x0030 MOVL	(AX), AX            ;; dereference pointer receiver..
  0x0032 MOVL	AX, (SP)            ;; ..and move (i.e. copy) the resulting value to argument #1

  ;; forward (copy) arguments #2 & #3 then call the wrappee
  0x0035 MOVL	"".a+48(SP), AX
  0x0039 MOVL	AX, 4(SP)
  0x003d MOVL	"".b+52(SP), AX
  0x0041 MOVL	AX, 8(SP)
  0x0045 CALL	"".Adder.AddVal(SB) ;; call the wrapped method

  ;; copy return value from wrapped method then return
  0x004a MOVL	16(SP), AX
  0x004e MOVL	AX, "".~r2+56(SP)
  ;; ...omitted frame-pointer stuff...
  0x005b RET

  ;; throw a panic with a detailed error
  0x005c CALL	runtime.panicwrap(SB)

  ;; ...omitted epilogues...
```

Очевидно, такая обёртка может вносить довольно заметные накладные расходы, учитывая всё копирование, необходимое для передачи аргументов туда и обратно; особенно если оборачиваемый метод состоит всего из нескольких инструкций.  
К счастью, на практике компилятор встроил бы (inline) оборачиваемый метод прямо в обёртку, чтобы амортизировать эти затраты (по крайней мере, когда это возможно).

Обратите внимание на директиву `WRAPPER` в определении символа, которая указывает, что этот метод не должен появляться в трассировках стека (чтобы не запутать конечного пользователя), а также не должен иметь возможности восстанавливаться (recover) после паник, которые может выбросить оборачиваемый метод.
> WRAPPER: This is a wrapper function and should not count as disabling recover.

WRAPPER: это функция-обёртка, и она не должна считаться отключающей recover.

Функция `runtime.panicwrap`, которая выбрасывает панику, если получатель обёртки равен `nil`, говорит сама за себя; вот её полный листинг для справки ([src/runtime/error.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/error.go#L132-L157)):
```Go
// panicwrap generates a panic for a call to a wrapped value method
// with a nil pointer receiver.
//
// It is called from the generated wrapper code.
func panicwrap() {
    pc := getcallerpc()
    name := funcname(findfunc(pc))
    // name is something like "main.(*T).F".
    // We want to extract pkg ("main"), typ ("T"), and meth ("F").
    // Do it by finding the parens.
    i := stringsIndexByte(name, '(')
    if i < 0 {
        throw("panicwrap: no ( in " + name)
    }
    pkg := name[:i-1]
    if i+2 >= len(name) || name[i-1:i+2] != ".(*" {
        throw("panicwrap: unexpected string after package name: " + name)
    }
    name = name[i+2:]
    i = stringsIndexByte(name, ')')
    if i < 0 {
        throw("panicwrap: no ) in " + name)
    }
    if i+2 >= len(name) || name[i:i+2] != ")." {
        throw("panicwrap: unexpected string after type name: " + name)
    }
    typ := name[:i]
    meth := name[i+2:]
    panic(plainError("value method " + pkg + "." + typ + "." + meth + " called using nil *" + typ + " pointer"))
}
```

На этом с вызовами функций и методов всё, теперь сосредоточимся на основном блюде: интерфейсах.

## Анатомия интерфейса

### Обзор структур данных

Прежде чем мы сможем понять, как они работают, нам сначала нужно построить мысленную модель структур данных, из которых состоят интерфейсы, и того, как они расположены в памяти.  
Для этого мы бегло заглянем в пакет runtime, чтобы увидеть, как на самом деле выглядит интерфейс с точки зрения реализации Go.

**Структура `iface`**

`iface` — это корневой тип, который представляет интерфейс внутри среды выполнения ([src/runtime/runtime2.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/runtime2.go#L143-L146)).  
Его определение выглядит так:
```Go
type iface struct { // 16 bytes on a 64bit arch
    tab  *itab
    data unsafe.Pointer
}
```

Таким образом, интерфейс — это очень простая структура, хранящая 2 указателя:
- `tab` содержит адрес объекта `itab`, который включает в себя структуры данных, описывающие как тип интерфейса, так и тип данных, на которые он указывает.
- `data` — это «сырой» (т.е. `unsafe`) указатель на значение, хранящееся в интерфейсе.

Несмотря на чрезвычайную простоту, это определение уже даёт нам ценную информацию: поскольку интерфейсы могут хранить только указатели, *у любого конкретного значения, которое мы оборачиваем в интерфейс, придётся взять адрес*.  
Чаще всего это приводит к выделению памяти в куче, поскольку компилятор выбирает консервативный путь и заставляет получатель сбежать в кучу.  
Это справедливо даже для скалярных типов!

Мы можем доказать это несколькими строками кода ([escape.go](./escape.go)):
```Go
type Addifier interface{ Add(a, b int32) int32 }

type Adder struct{ name string }
//go:noinline
func (adder Adder) Add(a, b int32) int32 { return a + b }

func main() {
    adder := Adder{name: "myAdder"}
    adder.Add(10, 32)	      // doesn't escape
    Addifier(adder).Add(10, 32) // escapes
}
```
```Bash
$ GOOS=linux GOARCH=amd64 go tool compile -m escape.go
escape.go:13:10: Addifier(adder) escapes to heap
# ...
```

Можно даже наглядно увидеть получающееся выделение памяти в куче с помощью простого бенчмарка ([escape_test.go](./escape_test.go)):
```Go
func BenchmarkDirect(b *testing.B) {
    adder := Adder{id: 6754}
    for i := 0; i < b.N; i++ {
        adder.Add(10, 32)
    }
}

func BenchmarkInterface(b *testing.B) {
    adder := Adder{id: 6754}
    for i := 0; i < b.N; i++ {
        Addifier(adder).Add(10, 32)
    }
}
```
```Bash
$ GOOS=linux GOARCH=amd64 go tool compile -m escape_test.go 
# ...
escape_test.go:22:11: Addifier(adder) escapes to heap
# ...
```
```Bash
$ GOOS=linux GOARCH=amd64 go test -bench=. -benchmem ./escape_test.go
BenchmarkDirect-8      	2000000000	         1.60 ns/op	       0 B/op	       0 allocs/op
BenchmarkInterface-8   	100000000	         15.0 ns/op	       4 B/op	       1 allocs/op
```

Мы ясно видим, как каждый раз, когда мы создаём новый интерфейс `Addifier` и инициализируем его нашей переменной `adder`, на самом деле происходит выделение в куче размером `sizeof(Adder)`. 
Позже в этой главе мы увидим, как даже простые скалярные типы могут приводить к выделениям памяти в куче при использовании с интерфейсами.

Обратим внимание на следующую структуру данных: `itab`.

**Структура `itab`**

`itab` определена так ([src/runtime/runtime2.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/runtime2.go#L648-L658)):
```Go
type itab struct { // 40 bytes on a 64bit arch
    inter *interfacetype
    _type *_type
    hash  uint32 // copy of _type.hash. Used for type switches.
    _     [4]byte
    fun   [1]uintptr // variable sized. fun[0]==0 means _type does not implement inter.
}
```

`itab` — это сердце и мозг интерфейса.  

Во-первых, она включает в себя `_type` — внутреннее представление любого типа Go в среде выполнения.  
`_type` описывает все грани типа: его имя, его характеристики (например, размер, выравнивание...) и в некоторой степени даже то, как он себя ведёт (например, сравнение, хеширование...)!  
В данном случае поле `_type` описывает тип значения, хранящегося в интерфейсе, т.е. значения, на которое указывает указатель `data`.

Во-вторых, мы находим указатель на `interfacetype`, который является просто обёрткой вокруг `_type` с некоторой дополнительной информацией, специфичной для интерфейсов.  
Как и следовало ожидать, поле `inter` описывает тип самого интерфейса.

Наконец, массив `fun` содержит указатели на функции, составляющие виртуальную таблицу (таблицу диспетчеризации) интерфейса.  
Обратите внимание на комментарий `// variable sized`, означающий, что размер, с которым объявлен этот массив, *не имеет значения*.  
Позже в этой главе мы увидим, что компилятор отвечает за выделение памяти под этот массив и делает это независимо от указанного здесь размера. Аналогично, среда выполнения всегда обращается к этому массиву через «сырые» указатели, поэтому проверка границ здесь не применяется.

**Структура `_type`**

Как мы сказали выше, структура `_type` даёт полное описание типа Go.  
Она определена так ([src/runtime/type.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/type.go#L25-L43)):
```Go
type _type struct { // 48 bytes on a 64bit arch
    size       uintptr
    ptrdata    uintptr // size of memory prefix holding all pointers
    hash       uint32
    tflag      tflag
    align      uint8
    fieldalign uint8
    kind       uint8
    alg        *typeAlg
    // gcdata stores the GC type data for the garbage collector.
    // If the KindGCProg bit is set in kind, gcdata is a GC program.
    // Otherwise it is a ptrmask bitmap. See mbitmap.go for details.
    gcdata    *byte
    str       nameOff
    ptrToThis typeOff
}
```

К счастью, назначение большинства этих полей вполне очевидно.

Типы `nameOff` и `typeOff` — это смещения `int32` в метаданных, встроенных компоновщиком в итоговый исполняемый файл. Эти метаданные загружаются в структуры `runtime.moduledata` во время выполнения ([src/runtime/symtab.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/symtab.go#L352-L393)), которые должны показаться довольно знакомыми, если вам когда-либо приходилось изучать содержимое ELF-файла.  
Среда выполнения предоставляет вспомогательные функции, реализующие необходимую логику для следования этим смещениям через структуры `moduledata`, например `resolveNameOff` ([src/runtime/type.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/type.go#L168-L196)) и `resolveTypeOff` ([src/runtime/type.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/type.go#L202-L236)):
```Go
func resolveNameOff(ptrInModule unsafe.Pointer, off nameOff) name {}
func resolveTypeOff(ptrInModule unsafe.Pointer, off typeOff) *_type {}
```
Т.е., если `t` — это `_type`, вызов `resolveTypeOff(t, t.ptrToThis)` возвращает копию `t`.

**Структура `interfacetype`**

Наконец, вот структура `interfacetype` ([src/runtime/type.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/type.go#L342-L346)):
```Go
type interfacetype struct { // 80 bytes on a 64bit arch
    typ     _type
    pkgpath name
    mhdr    []imethod
}

type imethod struct {
    name nameOff
    ityp typeOff
}
```

Как уже упоминалось, `interfacetype` — это просто обёртка вокруг `_type` с некоторыми дополнительными метаданными, специфичными для интерфейсов.  
В текущей реализации эти метаданные в основном состоят из списка смещений, указывающих на соответствующие имена и типы методов, предоставляемых интерфейсом (`[]imethod`).

**Итог**

Вот обзор того, как выглядит `iface`, если представить его со всеми встроенными подтипами; надеюсь, это поможет связать всё воедино:
```Go
type iface struct { // `iface`
    tab *struct { // `itab`
        inter *struct { // `interfacetype`
            typ struct { // `_type`
                size       uintptr
                ptrdata    uintptr
                hash       uint32
                tflag      tflag
                align      uint8
                fieldalign uint8
                kind       uint8
                alg        *typeAlg
                gcdata     *byte
                str        nameOff
                ptrToThis  typeOff
            }
            pkgpath name
            mhdr    []struct { // `imethod`
                name nameOff
                ityp typeOff
            }
        }
        _type *struct { // `_type`
            size       uintptr
            ptrdata    uintptr
            hash       uint32
            tflag      tflag
            align      uint8
            fieldalign uint8
            kind       uint8
            alg        *typeAlg
            gcdata     *byte
            str        nameOff
            ptrToThis  typeOff
        }
        hash uint32
        _    [4]byte
        fun  [1]uintptr
    }
    data unsafe.Pointer
}
```

В этом разделе мы бегло прошлись по различным типам данных, из которых состоит интерфейс, чтобы начать строить мысленную модель различных шестерёнок общего механизма и того, как они взаимодействуют друг с другом.  
В следующем разделе мы узнаем, как эти структуры данных на самом деле вычисляются.

### Создание интерфейса

Теперь, когда мы бегло взглянули на все задействованные структуры данных, сосредоточимся на том, как они на самом деле выделяются и инициализируются.

Рассмотрим следующую программу ([iface.go](./iface.go)):
```Go
type Mather interface {
    Add(a, b int32) int32
    Sub(a, b int64) int64
}

type Adder struct{ id int32 }
//go:noinline
func (adder Adder) Add(a, b int32) int32 { return a + b }
//go:noinline
func (adder Adder) Sub(a, b int64) int64 { return a - b }

func main() {
    m := Mather(Adder{id: 6754})

    // This call just makes sure that the interface is actually used.
    // Without this call, the linker would see that the interface defined above
    // is in fact never used, and thus would optimize it out of the final
    // executable.
    m.Add(10, 32)
}
```

*ПРИМЕЧАНИЕ: в оставшейся части этой главы мы будем обозначать интерфейс `I`, содержащий тип `T`, как `<I,T>`. Например, `Mather(Adder{id: 6754})` создаёт экземпляр `iface<Mather, Adder>`.*

Давайте присмотримся к созданию экземпляра `iface<Mather, Adder>`:
```Go
m := Mather(Adder{id: 6754})
```
Эта единственная строка кода на Go на самом деле приводит в действие довольно сложный механизм, о чём свидетельствует ассемблерный листинг, сгенерированный компилятором:  
```Assembly
;; part 1: allocate the receiver
0x001d MOVL	$6754, ""..autotmp_1+36(SP)
;; part 2: set up the itab
0x0025 LEAQ	go.itab."".Adder,"".Mather(SB), AX
0x002c MOVQ	AX, (SP)
;; part 3: set up the data
0x0030 LEAQ	""..autotmp_1+36(SP), AX
0x0035 MOVQ	AX, 8(SP)
0x003a CALL	runtime.convT2I32(SB)
0x003f MOVQ	16(SP), AX
0x0044 MOVQ	24(SP), CX
```

Как видите, мы разбили вывод на три логические части.

**Часть 1: Выделение получателя**

```Assembly
0x001d MOVL	$6754, ""..autotmp_1+36(SP)
```

Константное десятичное значение `6754`, соответствующее ID нашего `Adder`, сохраняется в начале текущего фрейма стека.  
Оно сохраняется там для того, чтобы позже компилятор мог сослаться на него по адресу; зачем — мы увидим в части 3.

**Часть 2: Настройка itab**

```Assembly
0x0025 LEAQ	go.itab."".Adder,"".Mather(SB), AX
0x002c MOVQ	AX, (SP)
```

Похоже, компилятор уже создал необходимую `itab` для представления нашего интерфейса `iface<Mather, Adder>` и сделал её доступной через глобальный символ: `go.itab."".Adder,"".Mather`.  

Мы находимся в процессе построения интерфейса `iface<Mather, Adder>` и для этого загружаем эффективный адрес глобального символа `go.itab."".Adder,"".Mather` на вершину текущего фрейма стека.  
И снова, зачем — мы увидим в части 3.

Семантически это даёт нам что-то вроде следующего псевдокода:
```Go
tab := getSymAddr(`go.itab.main.Adder,main.Mather`).(*itab)
```
Вот и половина нашего интерфейса!

А теперь, раз уж мы здесь, давайте подробнее рассмотрим символ `go.itab."".Adder,"".Mather`.  
Как обычно, флаг компилятора `-S` может многое нам рассказать:
```
$ GOOS=linux GOARCH=amd64 go tool compile -S iface.go | grep -A 7 '^go.itab."".Adder,"".Mather'
go.itab."".Adder,"".Mather SRODATA dupok size=40
    0x0000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
    0x0010 8a 3d 5f 61 00 00 00 00 00 00 00 00 00 00 00 00  .=_a............
    0x0020 00 00 00 00 00 00 00 00                          ........
    rel 0+8 t=1 type."".Mather+0
    rel 8+8 t=1 type."".Adder+0
    rel 24+8 t=1 "".(*Adder).Add+0
    rel 32+8 t=1 "".(*Adder).Sub+0
```

Отлично. Разберём это по частям.

Первая часть объявляет символ и его атрибуты:
```
go.itab."".Adder,"".Mather SRODATA dupok size=40
```
Как обычно, поскольку мы смотрим непосредственно на промежуточный объектный файл, сгенерированный компилятором (т.е. компоновщик ещё не запускался), в именах символов всё ещё отсутствуют имена пакетов. Здесь ничего нового.  
Помимо этого, перед нами 40-байтовый глобальный объектный символ, который будет храниться в секции `.rodata` нашего бинарного файла.

Обратите внимание на директиву `dupok`, которая сообщает компоновщику, что этот символ может легально встречаться несколько раз во время компоновки: компоновщику придётся произвольно выбрать один из них.  
Почему авторы Go считают, что этот символ может оказаться продублирован, я не уверен. Не стесняйтесь создать issue, если знаете больше.  
*[ОБНОВЛЕНИЕ: мы обсудили этот вопрос в [issue #7: How you can get duplicated go.itab interface definitions](https://github.com/teh-cmc/go-internals/issues/7).]*

Вторая часть — это шестнадцатеричный дамп 40 байт данных, связанных с символом. Т.е. это сериализованное представление структуры `itab`:
```
0x0000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
0x0010 8a 3d 5f 61 00 00 00 00 00 00 00 00 00 00 00 00  .=_a............
0x0020 00 00 00 00 00 00 00 00                          ........
```
Как видите, на данный момент эти данные — в основном просто куча нулей. Компоновщик позаботится об их заполнении, как мы увидим через минуту.

Заметьте, однако, что среди всех этих нулей 4 байта всё же установлены — по смещению `0x10+4`.  
Если мы вернёмся к объявлению структуры `itab` и подпишем соответствующие смещения её полей:
```Go
type itab struct { // 40 bytes on a 64bit arch
    inter *interfacetype // offset 0x00 ($00)
    _type *_type	 // offset 0x08 ($08)
    hash  uint32	 // offset 0x10 ($16)
    _     [4]byte	 // offset 0x14 ($20)
    fun   [1]uintptr	 // offset 0x18 ($24)
			 // offset 0x20 ($32)
}
```
Мы увидим, что смещение `0x10+4` соответствует полю `hash uint32`: т.е. хеш, соответствующий нашему типу `main.Adder`, уже находится прямо в нашем объектном файле.

Третья и последняя часть перечисляет набор директив перемещения (relocation) для компоновщика:
```
rel 0+8 t=1 type."".Mather+0
rel 8+8 t=1 type."".Adder+0
rel 24+8 t=1 "".(*Adder).Add+0
rel 32+8 t=1 "".(*Adder).Sub+0
```

`rel 0+8 t=1 type."".Mather+0` говорит компоновщику заполнить первые 8 байт (`0+8`) содержимого адресом глобального объектного символа `type."".Mather`.  
`rel 8+8 t=1 type."".Adder+0` затем заполняет следующие 8 байт адресом `type."".Adder`, и так далее.

Как только компоновщик выполнит свою работу и обработает все эти директивы, наша 40-байтовая сериализованная `itab` будет завершена.  
В целом сейчас мы имеем что-то похожее на следующий псевдокод:
```Go
tab := getSymAddr(`go.itab.main.Adder,main.Mather`).(*itab)

// NOTE: The linker strips the `type.` prefix from these symbols when building
// the executable, so the final symbol names in the .rodata section of the
// binary will actually be `main.Mather` and `main.Adder` rather than
// `type.main.Mather` and `type.main.Adder`.
// Don't get tripped up by this when toying around with objdump.
tab.inter = getSymAddr(`type.main.Mather`).(*interfacetype)
tab._type = getSymAddr(`type.main.Adder`).(*_type)

tab.fun[0] = getSymAddr(`main.(*Adder).Add`).(uintptr)
tab.fun[1] = getSymAddr(`main.(*Adder).Sub`).(uintptr)
```

У нас есть готовая к использованию `itab`; если бы к ней ещё прилагались какие-то данные, получился бы хороший, законченный интерфейс.

**Часть 3: Настройка данных**

```Assembly
0x0030 LEAQ	""..autotmp_1+36(SP), AX
0x0035 MOVQ	AX, 8(SP)
0x003a CALL	runtime.convT2I32(SB)
0x003f MOVQ	16(SP), AX
0x0044 MOVQ	24(SP), CX
```

Вспомним из части 1, что вершина стека `(SP)` сейчас содержит адрес `go.itab."".Adder,"".Mather` (аргумент #1).  
Также вспомним из части 2, что мы сохранили десятичную константу `$6754` в `""..autotmp_1+36(SP)`: теперь мы загружаем эффективный адрес этой константы чуть ниже вершины фрейма стека, в 8(SP) (аргумент #2).

Эти два указателя — два аргумента, которые мы передаём в `runtime.convT2I32`, который нанесёт последние штрихи, чтобы создать и вернуть наш законченный интерфейс.  
Давайте рассмотрим её поближе ([src/runtime/iface.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/iface.go#L433-L451)):
```Go
func convT2I32(tab *itab, elem unsafe.Pointer) (i iface) {
    t := tab._type
    /* ...omitted debug stuff... */
    var x unsafe.Pointer
    if *(*uint32)(elem) == 0 {
        x = unsafe.Pointer(&zeroVal[0])
    } else {
        x = mallocgc(4, t, false)
        *(*uint32)(x) = *(*uint32)(elem)
    }
    i.tab = tab
    i.data = x
    return
}
```

Итак, `runtime.convT2I32` делает 4 вещи:
1. Создаёт новую структуру `iface` `i` (если быть педантичным, её создаёт вызывающая сторона.. но это не важно).
2. Присваивает только что переданный ей указатель на `itab` в `i.tab`.
3. **Выделяет в куче новый объект типа `i.tab._type`**, затем копирует значение, на которое указывает второй аргумент `elem`, в этот новый объект.
4. Возвращает итоговый интерфейс.

В целом этот процесс довольно прост, хотя 3-й шаг в данном конкретном случае включает некоторые хитрые детали реализации, вызванные тем, что наш тип `Adder` фактически является скалярным типом.  
Мы подробнее рассмотрим взаимодействие скалярных типов и интерфейсов в разделе об [особых случаях интерфейсов](#интерфейс-содержащий-скалярный-тип).

Концептуально мы добились следующего (псевдокод):
```Go
tab := getSymAddr(`go.itab.main.Adder,main.Mather`).(*itab)
elem := getSymAddr(`""..autotmp_1+36(SP)`).(*int32)

i := runtime.convTI32(tab, unsafe.Pointer(elem))

assert(i.tab == tab)
assert(*(*int32)(i.data) == 6754) // same value..
assert((*int32)(i.data) != elem)  // ..but different (al)locations!
```

Чтобы подвести итог всему произошедшему, вот полная аннотированная версия ассемблерного кода для всех 3 частей:
```Assembly
0x001d MOVL	$6754, ""..autotmp_1+36(SP)         ;; create an addressable $6754 value at 36(SP)
0x0025 LEAQ	go.itab."".Adder,"".Mather(SB), AX  ;; set up go.itab."".Adder,"".Mather..
0x002c MOVQ	AX, (SP)                            ;; ..as first argument (tab *itab)
0x0030 LEAQ	""..autotmp_1+36(SP), AX            ;; set up &36(SP)..
0x0035 MOVQ	AX, 8(SP)                           ;; ..as second argument (elem unsafe.Pointer)
0x003a CALL	runtime.convT2I32(SB)               ;; call convT2I32(go.itab."".Adder,"".Mather, &$6754)
0x003f MOVQ	16(SP), AX                          ;; AX now holds i.tab (go.itab."".Adder,"".Mather)
0x0044 MOVQ	24(SP), CX                          ;; CX now holds i.data (&$6754, somewhere on the heap)
```
Помните, что всё это началось с одной-единственной строки: `m := Mather(Adder{id: 6754})`.

Наконец-то у нас есть законченный, работающий интерфейс.

### Восстановление `itab` из исполняемого файла

В предыдущем разделе мы выгрузили содержимое `go.itab."".Adder,"".Mather` непосредственно из объектных файлов, сгенерированных компилятором, и в итоге увидели в основном набор нулей (за исключением значения `hash`):
```
$ GOOS=linux GOARCH=amd64 go tool compile -S iface.go | grep -A 3 '^go.itab."".Adder,"".Mather'
go.itab."".Adder,"".Mather SRODATA dupok size=40
    0x0000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
    0x0010 8a 3d 5f 61 00 00 00 00 00 00 00 00 00 00 00 00  .=_a............
    0x0020 00 00 00 00 00 00 00 00                          ........
```

Чтобы лучше понять, как данные располагаются в итоговом исполняемом файле, созданном компоновщиком, мы пройдёмся по сгенерированному ELF-файлу и вручную восстановим байты, составляющие `itab` нашего `iface<Mather, Adder>`.  
Надеюсь, это позволит нам увидеть, как выглядит наша `itab` после того, как компоновщик сделал свою работу.

Первым делом соберём бинарный файл `iface`: `GOOS=linux GOARCH=amd64 go build -o iface.bin iface.go`.

**Шаг 1: Найти `.rodata`**

Выведем заголовки секций в поисках `.rodata`; в этом нам поможет `readelf`:
```Bash
$ readelf -St -W iface.bin
There are 22 section headers, starting at offset 0x190:

Section Headers:
  [Nr] Name
       Type            Address          Off    Size   ES   Lk Inf Al
       Flags
  [ 0] 
       NULL            0000000000000000 000000 000000 00   0   0  0
       [0000000000000000]: 
  [ 1] .text
       PROGBITS        0000000000401000 001000 04b3cf 00   0   0 16
       [0000000000000006]: ALLOC, EXEC
  [ 2] .rodata
       PROGBITS        000000000044d000 04d000 028ac4 00   0   0 32
       [0000000000000002]: ALLOC
## ...omitted rest of output...
```
Что нам действительно нужно — это (десятичное) смещение секции, так что применим немного магии конвейеров:
```Bash
$ readelf -St -W iface.bin | \
  grep -A 1 .rodata | \
  tail -n +2 | \
  awk '{print "ibase=16;"toupper($3)}' | \
  bc
315392
```

Это означает, что `fseek` на 315392 байт в нашем бинарном файле должен поставить нас прямо в начало секции `.rodata`.  
Теперь нам нужно сопоставить эту позицию в файле с адресом в виртуальной памяти.

**Шаг 2: Найти адрес в виртуальной памяти (VMA) секции `.rodata`**

VMA — это виртуальный адрес, по которому секция будет отображена после того, как ОС загрузит бинарный файл в память. Т.е. это адрес, который мы будем использовать для обращения к символу во время выполнения.

Причина, по которой нас в данном случае интересует VMA, в том, что мы не можем напрямую спросить у `readelf` или `objdump` смещение конкретного символа (насколько мне известно). Зато мы можем спросить VMA конкретного символа.  
В сочетании с простой арифметикой мы сможем построить соответствие между VMA и смещениями и наконец найти смещения нужных нам символов.

Найти VMA секции `.rodata` ничуть не сложнее, чем найти её смещение, просто это другой столбец:
```Bash
$ readelf -St -W iface.bin | \
  grep -A 1 .rodata | \
  tail -n +2 | \
  awk '{print "ibase=16;"toupper($2)}' | \
  bc
4509696
```

Итак, вот что мы знаем на данный момент: секция `.rodata` расположена по смещению `$315392` (= `0x04d000`) в ELF-файле и будет отображена по виртуальному адресу `$4509696` (= `0x44d000`) во время выполнения.

Теперь нам нужны VMA и размер искомого символа:
- Его VMA (косвенно) позволит нам найти его внутри исполняемого файла.
- Его размер скажет нам, сколько данных извлечь, когда мы найдём правильное смещение.

**Шаг 3: Найти VMA и размер `go.itab.main.Adder,main.Mather`**

`objdump` предоставит их нам.

Сначала найдём символ:
```Bash
$ objdump -t -j .rodata iface.bin | grep "go.itab.main.Adder,main.Mather"
0000000000475140 g     O .rodata	0000000000000028 go.itab.main.Adder,main.Mather
```

Затем получим его VMA в десятичном виде:
```Bash
$ objdump -t -j .rodata iface.bin | \
  grep "go.itab.main.Adder,main.Mather" | \
  awk '{print "ibase=16;"toupper($1)}' | \
  bc
4673856
```

И наконец, получим его размер в десятичном виде:
```Bash
$ objdump -t -j .rodata iface.bin | \
  grep "go.itab.main.Adder,main.Mather" | \
  awk '{print "ibase=16;"toupper($5)}' | \
  bc
40
```

Итак, `go.itab.main.Adder,main.Mather` будет отображён по виртуальному адресу `$4673856` (= `0x475140`) во время выполнения и имеет размер 40 байт (что мы уже знали, так как это размер структуры `itab`).

**Шаг 4: Найти и извлечь `go.itab.main.Adder,main.Mather`**

Теперь у нас есть все элементы, необходимые для того, чтобы найти `go.itab.main.Adder,main.Mather` в нашем бинарном файле.  

Напомним, что мы знаем на данный момент:
```
.rodata offset: 0x04d000 == $315392
.rodata VMA: 0x44d000 == $4509696

go.itab.main.Adder,main.Mather VMA: 0x475140 == $4673856
go.itab.main.Adder,main.Mather size: 0x24 = $40
```

Если `$315392` (смещение `.rodata`) соответствует $4509696 (VMA `.rodata`), а VMA `go.itab.main.Adder,main.Mather` равен `$4673856`, то смещение `go.itab.main.Adder,main.Mather` внутри исполняемого файла равно:  
`sym.offset = sym.vma - section.vma + section.offset = $4673856 - $4509696 + $315392 = $479552`.

Теперь, когда мы знаем и смещение, и размер данных, мы можем достать старый добрый `dd` и извлечь «сырые» байты прямо из исполняемого файла:  
```Bash
$ dd if=iface.bin of=/dev/stdout bs=1 count=40 skip=479552 2>/dev/null | hexdump
0000000 bd20 0045 0000 0000 ed40 0045 0000 0000
0000010 3d8a 615f 0000 0000 c2d0 0044 0000 0000
0000020 c350 0044 0000 0000                    
0000028
```

Это определённо выглядит как безоговорочная победа.. но так ли это на самом деле? Может, мы просто выгрузили 40 совершенно случайных, не связанных между собой байт? Кто знает?  
Есть по крайней мере один способ убедиться: сравним хеш типа, найденный в нашем бинарном дампе (по смещению `0x10+4` -> `0x615f3d8a`), с тем, что загружает среда выполнения ([iface_type_hash.go](./iface_type_hash.go)):
```Go
// simplified definitions of runtime's iface & itab types
type iface struct {
    tab  *itab
    data unsafe.Pointer
}
type itab struct {
    inter uintptr
    _type uintptr
    hash  uint32
    _     [4]byte
    fun   [1]uintptr
}

func main() {
    m := Mather(Adder{id: 6754})

    iface := (*iface)(unsafe.Pointer(&m))
    fmt.Printf("iface.tab.hash = %#x\n", iface.tab.hash) // 0x615f3d8a
}
```

Совпадает! `fmt.Printf("iface.tab.hash = %#x\n", iface.tab.hash)` даёт нам `0x615f3d8a`, что соответствует значению, которое мы извлекли из содержимого ELF-файла.

**Итог**

Мы восстановили полную `itab` для нашего интерфейса `iface<Mather, Adder>`; всё это есть в исполняемом файле, просто ждёт своего использования и уже содержит всю информацию, которая понадобится среде выполнения, чтобы интерфейс вёл себя так, как мы ожидаем.

Конечно, поскольку `itab` в основном состоит из набора указателей на другие структуры данных, нам пришлось бы следовать по виртуальным адресам, присутствующим в извлечённом через `dd` содержимом, чтобы восстановить полную картину.  
Кстати об указателях: теперь мы можем ясно увидеть виртуальную таблицу для `iface<Mather, Adder>`; вот аннотированная версия содержимого `go.itab.main.Adder,main.Mather`:
```Bash
$ dd if=iface.bin of=/dev/stdout bs=1 count=40 skip=479552 2>/dev/null | hexdump
0000000 bd20 0045 0000 0000 ed40 0045 0000 0000
0000010 3d8a 615f 0000 0000 c2d0 0044 0000 0000
#                           ^^^^^^^^^^^^^^^^^^^
#                       offset 0x18+8: itab.fun[0]
0000020 c350 0044 0000 0000                    
#       ^^^^^^^^^^^^^^^^^^^
# offset 0x20+8: itab.fun[1]
0000028
```
```Bash
$ objdump -t -j .text iface.bin | grep 000000000044c2d0
000000000044c2d0 g     F .text	0000000000000079 main.(*Adder).Add
```
```Bash
$ objdump -t -j .text iface.bin | grep 000000000044c350
000000000044c350 g     F .text	000000000000007f main.(*Adder).Sub
```

Неудивительно, что виртуальная таблица для `iface<Mather, Adder>` содержит два указателя на методы: `main.(*Adder).add` и `main.(*Adder).sub`.  
Хотя на самом деле это *немного* удивительно: мы никогда не определяли эти два метода с получателями-указателями.  
Компилятор сгенерировал эти методы-обёртки за нас (как мы описали в [разделе «Неявное разыменование»](#неявное-разыменование)), потому что знает, что они нам понадобятся: поскольку интерфейс может хранить только указатели, а наша реализация этого интерфейса типом `Adder` предоставляет только методы с получателями-значениями, в какой-то момент нам придётся пройти через обёртку, если мы собираемся вызвать любой из этих методов через виртуальную таблицу интерфейса.

Это уже должно дать вам довольно хорошее представление о том, как динамическая диспетчеризация обрабатывается во время выполнения; именно её мы и рассмотрим в следующем разделе.

**Бонус**

Я набросал универсальный bash-скрипт, который можно использовать для выгрузки содержимого любого символа в любой секции ELF-файла ([dump_sym.sh](./dump_sym.sh)):
```Bash
# ./dump_sym.sh bin_path section_name sym_name
$ ./dump_sym.sh iface.bin .rodata go.itab.main.Adder,main.Mather
.rodata file-offset: 315392
.rodata VMA: 4509696
go.itab.main.Adder,main.Mather VMA: 4673856
go.itab.main.Adder,main.Mather SIZE: 40

0000000 bd20 0045 0000 0000 ed40 0045 0000 0000
0000010 3d8a 615f 0000 0000 c2d0 0044 0000 0000
0000020 c350 0044 0000 0000                    
0000028
```

Полагаю, должен существовать более простой способ сделать то, что делает этот скрипт, — может быть, какие-то загадочные флаги или малоизвестная жемчужина, спрятанная в дистрибутиве `binutils`.. кто знает.  
Если у вас есть подсказки, не стесняйтесь сообщить о них в issues.

## Динамическая диспетчеризация

В этом разделе мы наконец рассмотрим главную особенность интерфейсов: динамическую диспетчеризацию.  
В частности, мы посмотрим, как динамическая диспетчеризация работает «под капотом» и сколько нам приходится за неё платить.

### Косвенный вызов метода интерфейса

Вернёмся к нашему коду из предыдущих разделов ([iface.go](./iface.go)):
```Go
type Mather interface {
    Add(a, b int32) int32
    Sub(a, b int64) int64
}

type Adder struct{ id int32 }
//go:noinline
func (adder Adder) Add(a, b int32) int32 { return a + b }
//go:noinline
func (adder Adder) Sub(a, b int64) int64 { return a - b }

func main() {
    m := Mather(Adder{id: 6754})
    m.Add(10, 32)
}
```

Мы уже подробно рассмотрели большую часть того, что происходит в этом фрагменте кода: как создаётся интерфейс `iface<Mather, Adder>`, как он располагается в итоговом исполняемом файле и как в итоге загружается средой выполнения.  
Осталось рассмотреть только одно — следующий за этим собственно косвенный вызов метода: `m.Add(10, 32)`.

Чтобы освежить память, присмотримся и к созданию интерфейса, и к самому вызову метода:
```Go
m := Mather(Adder{id: 6754})
m.Add(10, 32)
```
К счастью, у нас уже есть полностью аннотированная версия ассемблера, сгенерированного для создания экземпляра в первой строке (`m := Mather(Adder{id: 6754})`):
```Assembly
;; m := Mather(Adder{id: 6754})
0x001d MOVL	$6754, ""..autotmp_1+36(SP)         ;; create an addressable $6754 value at 36(SP)
0x0025 LEAQ	go.itab."".Adder,"".Mather(SB), AX  ;; set up go.itab."".Adder,"".Mather..
0x002c MOVQ	AX, (SP)                            ;; ..as first argument (tab *itab)
0x0030 LEAQ	""..autotmp_1+36(SP), AX            ;; set up &36(SP)..
0x0035 MOVQ	AX, 8(SP)                           ;; ..as second argument (elem unsafe.Pointer)
0x003a CALL	runtime.convT2I32(SB)               ;; runtime.convT2I32(go.itab."".Adder,"".Mather, &$6754)
0x003f MOVQ	16(SP), AX                          ;; AX now holds i.tab (go.itab."".Adder,"".Mather)
0x0044 MOVQ	24(SP), CX                          ;; CX now holds i.data (&$6754, somewhere on the heap)
```
А вот ассемблерный листинг для следующего за ним косвенного вызова метода (`m.Add(10, 32)`):
```Assembly
;; m.Add(10, 32)
0x0049 MOVQ	24(AX), AX
0x004d MOVQ	$137438953482, DX
0x0057 MOVQ	DX, 8(SP)
0x005c MOVQ	CX, (SP)
0x0060 CALL	AX
```

Со знаниями, накопленными в предыдущих разделах, эти несколько инструкций должны быть понятны без труда.

```Assembly
0x0049 MOVQ	24(AX), AX
```
После возврата из `runtime.convT2I32` в `AX` находится `i.tab`, который, как мы знаем, является указателем на `itab`; а конкретнее — в данном случае указателем на `go.itab."".Adder,"".Mather`.  
Разыменовав `AX` и сместившись на 24 байта вперёд, мы попадаем в `i.tab.fun`, что соответствует первой записи виртуальной таблицы.  
Напомним, как выглядит таблица смещений для `itab`:
```Go
type itab struct { // 32 bytes on a 64bit arch
    inter *interfacetype // offset 0x00 ($00)
    _type *_type	 // offset 0x08 ($08)
    hash  uint32	 // offset 0x10 ($16)
    _     [4]byte	 // offset 0x14 ($20)
    fun   [1]uintptr	 // offset 0x18 ($24)
			 // offset 0x20 ($32)
}
```

Как мы видели в предыдущем разделе, где восстанавливали итоговую `itab` непосредственно из исполняемого файла, `iface.tab.fun[0]` — это указатель на `main.(*Adder).add`, сгенерированный компилятором метод-обёртку, который оборачивает наш исходный метод с получателем-значением `main.Adder.add`.

```Assembly
0x004d MOVQ	$137438953482, DX
0x0057 MOVQ	DX, 8(SP)
```
Мы сохраняем `10` и `32` на вершине стека в качестве аргументов #2 и #3.

```Assembly
0x005c MOVQ	CX, (SP)
0x0060 CALL	AX
```
После возврата из `runtime.convT2I32` в `CX` находится `i.data`, который является указателем на наш экземпляр `Adder`.  
Мы перемещаем этот указатель на вершину стека в качестве аргумента #1, чтобы соблюсти соглашение о вызовах: получатель метода всегда должен передаваться первым аргументом.

Наконец, когда стек полностью подготовлен, мы можем выполнить собственно вызов.

Завершим этот раздел полным аннотированным ассемблерным листингом всего процесса:
```Assembly
;; m := Mather(Adder{id: 6754})
0x001d MOVL	$6754, ""..autotmp_1+36(SP)         ;; create an addressable $6754 value at 36(SP)
0x0025 LEAQ	go.itab."".Adder,"".Mather(SB), AX  ;; set up go.itab."".Adder,"".Mather..
0x002c MOVQ	AX, (SP)                            ;; ..as first argument (tab *itab)
0x0030 LEAQ	""..autotmp_1+36(SP), AX            ;; set up &36(SP)..
0x0035 MOVQ	AX, 8(SP)                           ;; ..as second argument (elem unsafe.Pointer)
0x003a CALL	runtime.convT2I32(SB)               ;; runtime.convT2I32(go.itab."".Adder,"".Mather, &$6754)
0x003f MOVQ	16(SP), AX                          ;; AX now holds i.tab (go.itab."".Adder,"".Mather)
0x0044 MOVQ	24(SP), CX                          ;; CX now holds i.data (&$6754, somewhere on the heap)
;; m.Add(10, 32)
0x0049 MOVQ	24(AX), AX                          ;; AX now holds (*iface.tab)+0x18, i.e. iface.tab.fun[0]
0x004d MOVQ	$137438953482, DX                   ;; move (32,10) to..
0x0057 MOVQ	DX, 8(SP)                           ;; ..the top of the stack (arguments #3 & #2)
0x005c MOVQ	CX, (SP)                            ;; CX, which holds &$6754 (i.e., our receiver), gets moved to
                                                    ;; ..the top of stack (argument #1 -> receiver)
0x0060 CALL	AX                                  ;; you know the drill
```

Теперь у нас есть ясная картина всего механизма, необходимого для работы интерфейсов и виртуальных вызовов методов.  
В следующем разделе мы измерим реальную стоимость этого механизма — как в теории, так и на практике.

### Накладные расходы

Как мы видели, реализация интерфейсов перекладывает большую часть работы на компилятор и компоновщик. С точки зрения производительности это, очевидно, очень хорошая новость: мы действительно хотим максимально разгрузить среду выполнения.  
Существуют некоторые особые случаи, когда создание экземпляра интерфейса может потребовать работы и от среды выполнения (например, семейство функций `runtime.convT2*`), хотя на практике они встречаются не так часто.  
Мы узнаем больше об этих пограничных случаях в [разделе, посвящённом особым случаям интерфейсов](#особые-случаи-и-трюки-компилятора). А пока сосредоточимся исключительно на накладных расходах виртуальных вызовов методов и проигнорируем разовые затраты, связанные с созданием экземпляра.

Как только интерфейс корректно создан, вызов его методов — это не более чем прохождение через ещё один уровень косвенности по сравнению с обычным статически диспетчеризуемым вызовом (т.е. разыменование `itab.fun` по нужному индексу).  
Поэтому можно было бы предположить, что этот процесс практически бесплатен.. и это было бы отчасти верно, но не совсем: теория немного хитрая, а реальность — ещё хитрее.

#### Теория: краткое напоминание о современных процессорах

Дополнительная косвенность, присущая виртуальным вызовам, сама по себе практически бесплатна, *пока она в какой-то мере предсказуема с точки зрения процессора*.  
Современные процессоры — очень агрессивные звери: они агрессивно кешируют, агрессивно предварительно загружают как инструкции, так и данные, агрессивно заранее выполняют код и даже переупорядочивают и распараллеливают его по своему усмотрению.  
Вся эта дополнительная работа выполняется независимо от того, хотим мы этого или нет, поэтому нам всегда следует стараться не мешать усилиям процессора быть сверхумным, чтобы все эти драгоценные такты не тратились впустую.

Именно здесь виртуальные вызовы методов могут быстро стать проблемой.

В случае статически диспетчеризуемого вызова процессор заранее знает о предстоящем ветвлении в программе и соответственно предварительно загружает необходимые инструкции. С точки зрения производительности это обеспечивает плавный, прозрачный переход от одной ветви программы к другой.  
При динамической диспетчеризации, напротив, процессор не может заранее знать, куда направится программа: всё зависит от вычислений, результаты которых по определению неизвестны до времени выполнения. Чтобы компенсировать это, процессор применяет различные алгоритмы и эвристики, чтобы угадать, куда программа перейдёт дальше (т.е. «предсказание ветвлений»).

Если процессор угадывает правильно, можно ожидать, что динамическое ветвление будет почти столь же эффективным, как статическое, поскольку инструкции точки назначения всё равно уже предварительно загружены в кеши процессора.

Однако если он ошибается, всё может стать довольно неприятно: во-первых, конечно, нам придётся заплатить за дополнительную косвенность плюс соответствующую (медленную) загрузку из основной памяти (т.е. процессор фактически простаивает), чтобы загрузить правильные инструкции в кеш L1i. Хуже того, нам придётся заплатить за то, что процессор откатывает собственные ошибки и сбрасывает конвейер инструкций после неверного предсказания ветвления.  
Ещё один важный недостаток динамической диспетчеризации в том, что она по определению делает встраивание (inlining) невозможным: нельзя встроить то, о чём не знаешь заранее.

В общем и целом, по крайней мере в теории, вполне возможно получить огромную разницу в производительности между прямым вызовом встроенной функции F и вызовом той же функции, которую не удалось встроить и которой пришлось пройти через дополнительные уровни косвенности, а может, ещё и попасть по пути на неверное предсказание ветвления.

Вот, в общем-то, и вся теория.  
Однако когда речь идёт о современном железе, к теории всегда следует относиться с осторожностью.

Давайте измерим всё это.

#### Практика: бенчмарки

Первым делом немного информации о процессоре, на котором мы работаем:
```Bash
$ lscpu | sed -nr '/Model name/ s/.*:\s*(.* @ .*)/\1/p'
Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
```

Определим интерфейс, используемый в наших бенчмарках, так ([iface_bench_test.go](./iface_bench_test.go)):
```Go
type identifier interface {
    idInline() int32
    idNoInline() int32
}

type id32 struct{ id int32 }

// NOTE: Use pointer receivers so we don't measure the extra overhead incurred by
// autogenerated wrappers as part of our results.

func (id *id32) idInline() int32 { return id.id }
//go:noinline
func (id *id32) idNoInline() int32 { return id.id }
```

**Набор бенчмарков A: один экземпляр, много вызовов, со встраиванием и без**

В первых двух бенчмарках мы попробуем вызывать невстроенный метод в плотном цикле как на значении `*Adder`, так и на интерфейсе `iface<Mather, *Adder>`:
```Go
var escapeMePlease *id32
// escapeToHeap makes sure that `id` escapes to the heap.
//
// In simple situations such as some of the benchmarks present in this file,
// the compiler is able to statically infer the underlying type of the
// interface (or rather the type of the data it points to, to be pedantic) and
// ends up replacing what should have been a dynamic method call by a
// static call.
// This anti-optimization prevents this extra cleverness.
//
//go:noinline
func escapeToHeap(id *id32) identifier {
    escapeMePlease = id
    return escapeMePlease
}

var myID int32

func BenchmarkMethodCall_direct(b *testing.B) {
    b.Run("single/noinline", func(b *testing.B) {
        m := escapeToHeap(&id32{id: 6754}).(*id32)
        for i := 0; i < b.N; i++ {
            // CALL "".(*id32).idNoInline(SB)
            // MOVL 8(SP), AX
            // MOVQ "".&myID+40(SP), CX
            // MOVL AX, (CX)
            myID = m.idNoInline()
        }
    })
}

func BenchmarkMethodCall_interface(b *testing.B) {
    b.Run("single/noinline", func(b *testing.B) {
        m := escapeToHeap(&id32{id: 6754})
        for i := 0; i < b.N; i++ {
            // MOVQ 32(AX), CX
            // MOVQ "".m.data+40(SP), DX
            // MOVQ DX, (SP)
            // CALL CX
            // MOVL 8(SP), AX
            // MOVQ "".&myID+48(SP), CX
            // MOVL AX, (CX)
            myID = m.idNoInline()
        }
    })
}
```

Мы ожидаем, что оба бенчмарка будут выполняться A) чрезвычайно быстро и B) почти с одинаковой скоростью.

Учитывая плотность цикла, можно ожидать, что в обоих бенчмарках данные (получатель и vtable) и инструкции (`"".(*id32).idNoInline`) уже будут находиться в кешах L1d/L1i процессора на каждой итерации цикла. Т.е. производительность должна быть ограничена исключительно процессором.

Однако `BenchmarkMethodCall_interface` должен работать немного медленнее (в масштабе наносекунд), так как ему приходится нести накладные расходы на поиск и копирование нужного указателя из виртуальной таблицы (которая, впрочем, уже находится в кеше L1).  
Поскольку инструкция `CALL CX` сильно зависит от результата этих нескольких дополнительных инструкций, необходимых для обращения к vtable, у процессора нет иного выбора, кроме как выполнить всю эту дополнительную логику последовательно, упуская любую возможность параллелизма на уровне инструкций.  
В конечном счёте именно это — основная причина, по которой мы ожидаем, что «интерфейсная» версия будет работать немного медленнее.

Для «прямой» версии получаем следующие результаты:
```Bash
$ go test -run=NONE -o iface_bench_test.bin iface_bench_test.go && \
  perf stat --cpu=1 \
  taskset 2 \
  ./iface_bench_test.bin -test.cpu=1 -test.benchtime=1s -test.count=3 \
      -test.bench='BenchmarkMethodCall_direct/single/noinline'
BenchmarkMethodCall_direct/single/noinline         	2000000000	         1.81 ns/op
BenchmarkMethodCall_direct/single/noinline         	2000000000	         1.80 ns/op
BenchmarkMethodCall_direct/single/noinline         	2000000000	         1.80 ns/op

 Performance counter stats for 'CPU(s) 1':

      11702.303843      cpu-clock (msec)          #    1.000 CPUs utilized          
             2,481      context-switches          #    0.212 K/sec                  
                 1      cpu-migrations            #    0.000 K/sec                  
             7,349      page-faults               #    0.628 K/sec                  
    43,726,491,825      cycles                    #    3.737 GHz                    
   110,979,100,648      instructions              #    2.54  insn per cycle         
    19,646,440,556      branches                  # 1678.852 M/sec                  
           566,424      branch-misses             #    0.00% of all branches        

      11.702332281 seconds time elapsed
```
А вот для «интерфейсной» версии:
```Bash
$ go test -run=NONE -o iface_bench_test.bin iface_bench_test.go && \
  perf stat --cpu=1 \
  taskset 2 \
  ./iface_bench_test.bin -test.cpu=1 -test.benchtime=1s -test.count=3 \
      -test.bench='BenchmarkMethodCall_interface/single/noinline'
BenchmarkMethodCall_interface/single/noinline         	2000000000	         1.95 ns/op
BenchmarkMethodCall_interface/single/noinline         	2000000000	         1.96 ns/op
BenchmarkMethodCall_interface/single/noinline         	2000000000	         1.96 ns/op

 Performance counter stats for 'CPU(s) 1':

      12709.383862      cpu-clock (msec)          #    1.000 CPUs utilized          
             3,003      context-switches          #    0.236 K/sec                  
                 1      cpu-migrations            #    0.000 K/sec                  
            10,524      page-faults               #    0.828 K/sec                  
    47,301,533,147      cycles                    #    3.722 GHz                    
   124,467,105,161      instructions              #    2.63  insn per cycle         
    19,878,711,448      branches                  # 1564.097 M/sec                  
           761,899      branch-misses             #    0.00% of all branches        

      12.709412950 seconds time elapsed
```

Результаты соответствуют нашим ожиданиям: «интерфейсная» версия действительно немного медленнее, примерно на 0,15 наносекунды за итерацию, т.е. замедление ~8%.  
8% поначалу может показаться заметной разницей, но нужно помнить, что A) это измерения в масштабе наносекунд и B) вызываемый метод выполняет так мало работы, что накладные расходы на вызов ещё сильнее бросаются в глаза.

Глядя на количество инструкций в каждом бенчмарке, мы видим, что версии на основе интерфейса пришлось выполнить примерно на 14 миллиардов инструкций больше, чем «прямой» версии (`110,979,100,648` против `124,467,105,161`), хотя оба бенчмарка выполнили `6,000,000,000` (`2,000,000,000\*3`) итераций.  
Как мы уже упоминали, процессор не может распараллелить эти дополнительные инструкции, поскольку от них зависит `CALL`, что весьма наглядно отражается в соотношении инструкций за такт: оба бенчмарка в итоге имеют схожий IPC (`2.54` против `2.63`), хотя у «интерфейсной» версии в целом гораздо больше работы.  
Это отсутствие параллелизма выливается в дополнительные ~3,5 миллиарда тактов процессора для «интерфейсной» версии, на которые и уходят измеренные нами дополнительные 0,15 нс.

А что произойдёт, если позволить компилятору встроить вызов метода?

```Go
var myID int32

func BenchmarkMethodCall_direct(b *testing.B) {
    b.Run("single/inline", func(b *testing.B) {
        m := escapeToHeap(&id32{id: 6754}).(*id32)
        b.ResetTimer()
        for i := 0; i < b.N; i++ {
            // MOVL (DX), SI
            // MOVL SI, (CX)
            myID = m.idInline()
        }
    })
}

func BenchmarkMethodCall_interface(b *testing.B) {
    b.Run("single/inline", func(b *testing.B) {
        m := escapeToHeap(&id32{id: 6754})
        b.ResetTimer()
        for i := 0; i < b.N; i++ {
            // MOVQ 32(AX), CX
            // MOVQ "".m.data+40(SP), DX
            // MOVQ DX, (SP)
            // CALL CX
            // MOVL 8(SP), AX
            // MOVQ "".&myID+48(SP), CX
            // MOVL AX, (CX)
            myID = m.idNoInline()
        }
    })
}
```

Сразу бросаются в глаза две вещи:
- `BenchmarkMethodCall_direct`: благодаря встраиванию вызов свёлся к простой паре перемещений в памяти.
- `BenchmarkMethodCall_interface`: из-за динамической диспетчеризации компилятор не смог встроить вызов, поэтому сгенерированный ассемблер в итоге в точности такой же, как и раньше.

Мы даже не будем запускать `BenchmarkMethodCall_interface`, поскольку код ничуть не изменился.  
А вот на «прямую» версию взглянем:
```Bash
$ go test -run=NONE -o iface_bench_test.bin iface_bench_test.go && \
  perf stat --cpu=1 \
  taskset 2 \
  ./iface_bench_test.bin -test.cpu=1 -test.benchtime=1s -test.count=3 \
      -test.bench='BenchmarkMethodCall_direct/single/inline'
BenchmarkMethodCall_direct/single/inline         	2000000000	         0.35 ns/op
BenchmarkMethodCall_direct/single/inline         	2000000000	         0.34 ns/op
BenchmarkMethodCall_direct/single/inline         	2000000000	         0.34 ns/op

 Performance counter stats for 'CPU(s) 1':

       2464.353001      cpu-clock (msec)          #    1.000 CPUs utilized          
               629      context-switches          #    0.255 K/sec                  
                 1      cpu-migrations            #    0.000 K/sec                  
             7,322      page-faults               #    0.003 M/sec                  
     9,026,867,915      cycles                    #    3.663 GHz                    
    41,580,825,875      instructions              #    4.61  insn per cycle         
     7,027,066,264      branches                  # 2851.485 M/sec                  
         1,134,955      branch-misses             #    0.02% of all branches        

       2.464386341 seconds time elapsed
```

Как и ожидалось, теперь, когда накладные расходы на вызов исчезли, это работает до смешного быстро.  
При ~0,34 нс на операцию для «прямой» встроенной версии «интерфейсная» версия теперь медленнее на ~475% — весьма резкий скачок по сравнению с разницей в ~8%, которую мы измерили ранее с отключённым встраиванием.

Обратите внимание, как теперь, когда ветвление, присущее вызову метода, исчезло, процессор может гораздо эффективнее распараллеливать и спекулятивно выполнять оставшиеся инструкции, достигая IPC 4,61.

**Набор бенчмарков B: много экземпляров, много невстроенных вызовов, малый/большой/псевдослучайный шаг итерации**

Во втором наборе бенчмарков мы рассмотрим более приближённую к реальности ситуацию, в которой итератор проходит по срезу объектов, у всех из которых есть общий метод, и вызывает его для каждого объекта.  
Чтобы лучше имитировать реальность, мы отключим встраивание, поскольку большинство методов, вызываемых таким образом в реальной программе, скорее всего, будут достаточно сложными, чтобы компилятор их не встраивал (YMMV; хороший контрпример — интерфейс `sort.Interface` из стандартной библиотеки).

Мы определим 3 похожих бенчмарка, которые отличаются лишь способом доступа к этому срезу объектов; цель — смоделировать убывающие уровни дружественности к кешу:
1. В первом случае итератор проходит массив по порядку, вызывает метод, а затем на каждой итерации увеличивается на размер одного объекта.
1. Во втором случае итератор всё ещё проходит срез по порядку, но на этот раз увеличивается на значение, превышающее размер одной кеш-линии.
1. Наконец, в третьем случае итератор будет перемещаться по срезу псевдослучайно.

Во всех трёх случаях мы позаботимся о том, чтобы массив был достаточно большим и не помещался целиком ни в один из кешей процессора, чтобы смоделировать (не слишком точно) очень загруженный сервер, оказывающий сильное давление как на кеши процессора, так и на основную память.

Вот краткая сводка характеристик процессора, исходя из которых мы и спроектируем бенчмарки:
```Bash
$ lscpu | sed -nr '/Model name/ s/.*:\s*(.* @ .*)/\1/p'
Intel(R) Core(TM) i7-7700HQ CPU @ 2.80GHz
$ lscpu | grep cache
L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            6144K
$ getconf LEVEL1_DCACHE_LINESIZE
64
$ getconf LEVEL1_ICACHE_LINESIZE
64
$ find /sys/devices/system/cpu/cpu0/cache/index{1,2,3} -name "shared_cpu_list" -exec cat {} \;
# (annotations are mine)
0,4 # L1 (hyperthreading)
0,4 # L2 (hyperthreading)
0-7 # L3 (shared + hyperthreading)
```

Вот как выглядит набор бенчмарков для «прямой» версии (бенчмарки, помеченные как `baseline`, вычисляют стоимость получения получателя в отдельности, чтобы мы могли вычесть эту стоимость из итоговых измерений):
```Go
const _maxSize = 2097152             // 2^21
const _maxSizeModMask = _maxSize - 1 // avoids a mod (%) in the hot path

var _randIndexes = [_maxSize]int{}
func init() {
    rand.Seed(42)
    for i := range _randIndexes {
        _randIndexes[i] = rand.Intn(_maxSize)
    }
}

func BenchmarkMethodCall_direct(b *testing.B) {
    adders := make([]*id32, _maxSize)
    for i := range adders {
        adders[i] = &id32{id: int32(i)}
    }
    runtime.GC()

    var myID int32

    b.Run("many/noinline/small_incr", func(b *testing.B) {
        var m *id32
        b.Run("baseline", func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                m = adders[i&_maxSizeModMask]
            }
        })
        b.Run("call", func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                m = adders[i&_maxSizeModMask]
                myID = m.idNoInline()
            }
        })
    })
    b.Run("many/noinline/big_incr", func(b *testing.B) {
        var m *id32
        b.Run("baseline", func(b *testing.B) {
            j := 0
            for i := 0; i < b.N; i++ {
                m = adders[j&_maxSizeModMask]
                j += 32
            }
        })
        b.Run("call", func(b *testing.B) {
            j := 0
            for i := 0; i < b.N; i++ {
                m = adders[j&_maxSizeModMask]
                myID = m.idNoInline()
                j += 32
            }
        })
    })
    b.Run("many/noinline/random_incr", func(b *testing.B) {
        var m *id32
        b.Run("baseline", func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                m = adders[_randIndexes[i&_maxSizeModMask]]
            }
        })
        b.Run("call", func(b *testing.B) {
            for i := 0; i < b.N; i++ {
                m = adders[_randIndexes[i&_maxSizeModMask]]
                myID = m.idNoInline()
            }
        })
    })
}
```
Набор бенчмарков для «интерфейсной» версии идентичен, за исключением того, что массив, как и следовало ожидать, инициализируется интерфейсными значениями вместо указателей на конкретный тип:
```Go
func BenchmarkMethodCall_interface(b *testing.B) {
    adders := make([]identifier, _maxSize)
    for i := range adders {
        adders[i] = identifier(&id32{id: int32(i)})
    }
    runtime.GC()

    /* ... */
}
```

Для «прямого» набора получаем следующие результаты:
```Bash
$ go test -run=NONE -o iface_bench_test.bin iface_bench_test.go && \
  benchstat <(
    taskset 2 ./iface_bench_test.bin -test.cpu=1 -test.benchtime=1s -test.count=3 \
      -test.bench='BenchmarkMethodCall_direct/many/noinline')
name                                                  time/op
MethodCall_direct/many/noinline/small_incr/baseline   0.99ns ± 3%
MethodCall_direct/many/noinline/small_incr/call       2.32ns ± 1% # 2.32 - 0.99 = 1.33ns
MethodCall_direct/many/noinline/big_incr/baseline     5.86ns ± 0%
MethodCall_direct/many/noinline/big_incr/call         17.1ns ± 1% # 17.1 - 5.86 = 11.24ns
MethodCall_direct/many/noinline/random_incr/baseline  8.80ns ± 0%
MethodCall_direct/many/noinline/random_incr/call      30.8ns ± 0% # 30.8 - 8.8 = 22ns
```
Здесь действительно никаких сюрпризов:
1. `small_incr`: будучи *чрезвычайно* дружественными к кешу, мы получаем результаты, схожие с предыдущим бенчмарком, который в цикле обращался к одному экземпляру.
2. `big_incr`: заставляя процессор загружать новую кеш-линию на каждой итерации, мы действительно видим заметный рост задержек, который, однако, никак не связан со стоимостью вызова: ~6 нс приходится на baseline, а остальное — это сочетание стоимости разыменования получателя для доступа к его полю `id` и копирования возвращаемого значения.
3. `random_incr`: те же замечания, что и для `big_incr`, за исключением того, что рост задержек ещё более выражен из-за A) псевдослучайных обращений и B) стоимости получения следующего индекса из предвычисленного массива индексов (что само по себе вызывает промахи кеша).

Как и подсказывает логика, вытеснение данных из d-кешей процессора, похоже, никак не влияет на задержку самого прямого вызова метода (встроенного или нет), хотя и замедляет всё, что его окружает.

А что насчёт динамической диспетчеризации?
```Bash
$ go test -run=NONE -o iface_bench_test.bin iface_bench_test.go && \
  benchstat <(
    taskset 2 ./iface_bench_test.bin -test.cpu=1 -test.benchtime=1s -test.count=3 \
      -test.bench='BenchmarkMethodCall_interface/many/inline')
name                                                     time/op
MethodCall_interface/many/noinline/small_incr/baseline   1.38ns ± 0%
MethodCall_interface/many/noinline/small_incr/call       3.48ns ± 0% # 3.48 - 1.38 = 2.1ns
MethodCall_interface/many/noinline/big_incr/baseline     6.86ns ± 0%
MethodCall_interface/many/noinline/big_incr/call         19.6ns ± 1% # 19.6 - 6.86 = 12.74ns
MethodCall_interface/many/noinline/random_incr/baseline  11.0ns ± 0%
MethodCall_interface/many/noinline/random_incr/call      34.7ns ± 0% # 34.7 - 11.0 = 23.7ns
```
Результаты чрезвычайно похожи, хотя в целом чуть-чуть медленнее просто из-за того, что на каждой итерации мы копируем из среза два четверных слова (т.е. оба поля интерфейса `identifier`) вместо одного (указателя на `id32`).

Причина, по которой это работает почти так же быстро, как «прямой» аналог, в том, что все интерфейсы в срезе разделяют общую `itab` (т.е. все они — интерфейсы `iface<Mather, Adder>`), поэтому связанная с ними виртуальная таблица никогда не покидает кеш L1d, и получение нужного указателя на метод на каждой итерации практически бесплатно.  
Аналогично, инструкции, составляющие тело метода `main.(*id32).idNoInline`, никогда не покидают кеш L1i.

Можно подумать, что на практике срез интерфейсов будет включать множество различных базовых типов (а значит, и vtable), что приведёт к вытеснению данных как из кеша L1i, так и из L1d, поскольку разные vtable будут вытеснять друг друга.  
Хотя в теории это верно, такие соображения, как правило, являются результатом многолетнего опыта использования более старых ООП-языков, таких как C++, которые (по крайней мере раньше) поощряли использование глубоко вложенных иерархий наследуемых классов и виртуальных вызовов в качестве основного инструмента абстракции.  
При достаточно больших иерархиях количество связанных vtable иногда могло становиться достаточно большим, чтобы вытеснять данные из кешей процессора при итерации по структуре данных, содержащей различные реализации виртуального класса (представьте, например, GUI-фреймворк, где всё является `Widget`, хранящимся в графоподобной структуре данных); тем более что, по крайней мере в C++, виртуальные классы обычно задают довольно сложное поведение, иногда с десятками методов, что приводит к довольно большим vtable и ещё большему давлению на кеш L1d.

В Go, напротив, совсем другие идиомы: ООП полностью выброшено за борт, система типов сделана плоской, а интерфейсы чаще всего используются для описания минимального, ограниченного поведения (в среднем не более нескольких методов, чему способствует то, что интерфейсы реализуются неявно), а не в качестве абстракции поверх более сложной многоуровневой иерархии типов.  
На практике в Go, как я обнаружил, очень редко приходится итерироваться по набору интерфейсов, содержащих много различных базовых типов. Конечно, YMMV.

Для любопытных — вот как выглядели бы результаты «прямой» версии с включённым встраиванием:
```Bash
name                                                time/op
MethodCall_direct/many/inline/small_incr            0.97ns ± 1% # 0.97ns
MethodCall_direct/many/inline/big_incr/baseline     5.96ns ± 1%
MethodCall_direct/many/inline/big_incr/call         11.9ns ± 1% # 11.9 - 5.96 = 5.94ns
MethodCall_direct/many/inline/random_incr/baseline  9.20ns ± 1%
MethodCall_direct/many/inline/random_incr/call      16.9ns ± 1% # 16.9 - 9.2 = 7.7ns
```
Это сделало бы «прямую» версию примерно в 2–3 раза быстрее «интерфейсной» в тех случаях, когда компилятор смог бы встроить вызов.  
Опять же, как мы упоминали ранее, ограниченные возможности текущего компилятора в отношении встраивания означают, что на практике такой выигрыш будет встречаться редко. И, конечно, часто бывают ситуации, когда у вас просто нет иного выбора, кроме как прибегнуть к виртуальным вызовам.

**Итог**

Эффективное измерение задержки виртуального вызова оказалось довольно сложной задачей, поскольку большая её часть — прямое следствие множества переплетённых побочных эффектов, вытекающих из очень сложных деталей реализации современного железа.

*В Go*, благодаря идиомам, поощряемым дизайном языка, и с учётом (текущих) ограничений компилятора в отношении встраивания, динамическую диспетчеризацию фактически можно считать практически бесплатной.  
Тем не менее, в случае сомнений всегда следует измерять свои горячие пути и смотреть на соответствующие счётчики производительности, чтобы с уверенностью утверждать, становится ли динамическая диспетчеризация проблемой или нет.

*(ПРИМЕЧАНИЕ: мы рассмотрим возможности компилятора по встраиванию в одной из следующих глав этой книги.*)

## Особые случаи и трюки компилятора

В этом разделе мы рассмотрим некоторые из наиболее распространённых особых случаев, с которыми мы ежедневно сталкиваемся при работе с интерфейсами.

К этому моменту у вас уже должно быть довольно ясное представление о том, как работают интерфейсы, поэтому здесь мы постараемся быть краткими.

### Пустой интерфейс

Структура данных пустого интерфейса — именно такая, какой вы её интуитивно представляете: `iface` без `itab`.  
Для этого есть две причины:
1. Поскольку у пустого интерфейса нет методов, всё, что связано с динамической диспетчеризацией, можно безопасно убрать из структуры данных.
1. Без виртуальной таблицы тип самого пустого интерфейса (не путать с типом данных, которые он хранит) всегда один и тот же (т.е. мы говорим о *пустом интерфейсе* как о едином, а не о *каком-то* пустом интерфейсе).

*ПРИМЕЧАНИЕ: аналогично нотации, которую мы использовали для `iface`, будем обозначать пустой интерфейс, содержащий тип T, как `eface<T>`*

`eface` — это корневой тип, который представляет пустой интерфейс внутри среды выполнения ([src/runtime/runtime2.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/runtime2.go#L148-L151)).  
Его определение выглядит так:
```Go
type eface struct { // 16 bytes on a 64bit arch
    _type *_type
    data  unsafe.Pointer
}
```
Где `_type` содержит информацию о типе значения, на которое указывает `data`.  
Как и ожидалось, `itab` полностью отсутствует.

Хотя пустой интерфейс мог бы просто переиспользовать структуру данных `iface` (в конце концов, она является надмножеством `eface`), среда выполнения предпочитает различать их по двум основным причинам: экономия памяти и ясность кода.

### Интерфейс, содержащий скалярный тип

Ранее в этой главе ([#Анатомия интерфейса](#обзор-структур-данных)) мы упоминали, что даже сохранение простого скалярного типа, такого как целое число, в интерфейсе приводит к выделению памяти в куче.  
Пришло время разобраться, почему и как.

Рассмотрим эти два бенчмарка ([eface_scalar_test.go](./eface_scalar_test.go)):
```Go
func BenchmarkEfaceScalar(b *testing.B) {
    var Uint uint32
    b.Run("uint32", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            Uint = uint32(i)
        }
    })
    var Eface interface{}
    b.Run("eface32", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            Eface = uint32(i)
        }
    })
}
```
```Bash
$ go test -benchmem -bench=. ./eface_scalar_test.go
BenchmarkEfaceScalar/uint32-8         	2000000000	   0.54 ns/op	  0 B/op     0 allocs/op
BenchmarkEfaceScalar/eface32-8        	 100000000	   12.3 ns/op	  4 B/op     1 allocs/op
```
1. Это разница в производительности на 2 порядка для простой операции присваивания, и
1. мы видим, что второму бенчмарку приходится выделять 4 дополнительных байта на каждой итерации.

Очевидно, во втором случае приводится в действие какой-то скрытый тяжёлый механизм: нам нужно взглянуть на сгенерированный ассемблер.

Для первого бенчмарка компилятор генерирует ровно то, что и следовало ожидать для операции присваивания:
```Assembly
;; Uint = uint32(i)
0x000d MOVL	DX, (AX)
```

Во втором бенчмарке, однако, всё становится гораздо сложнее:
```Assembly
;; Eface = uint32(i)
0x0050 MOVL	CX, ""..autotmp_3+36(SP)
0x0054 LEAQ	type.uint32(SB), AX
0x005b MOVQ	AX, (SP)
0x005f LEAQ	""..autotmp_3+36(SP), DX
0x0064 MOVQ	DX, 8(SP)
0x0069 CALL	runtime.convT2E32(SB)
0x006e MOVQ	24(SP), AX
0x0073 MOVQ	16(SP), CX
0x0078 MOVQ	"".&Eface+48(SP), DX
0x007d MOVQ	CX, (DX)
0x0080 MOVL	runtime.writeBarrier(SB), CX
0x0086 LEAQ	8(DX), DI
0x008a TESTL	CX, CX
0x008c JNE	148
0x008e MOVQ	AX, 8(DX)
0x0092 JMP	46
0x0094 CALL	runtime.gcWriteBarrier(SB)
0x0099 JMP	46
```
И это *только* присваивание, а не весь бенчмарк!  
Нам придётся изучить этот код по частям.

**Шаг 1: Создание интерфейса**

```Assembly
0x0050 MOVL	CX, ""..autotmp_3+36(SP)
0x0054 LEAQ	type.uint32(SB), AX
0x005b MOVQ	AX, (SP)
0x005f LEAQ	""..autotmp_3+36(SP), DX
0x0064 MOVQ	DX, 8(SP)
0x0069 CALL	runtime.convT2E32(SB)
0x006e MOVQ	24(SP), AX
0x0073 MOVQ	16(SP), CX
```

Эта первая часть листинга создаёт экземпляр пустого интерфейса `eface<uint32>`, который мы позже присвоим `Eface`.

Мы уже изучали похожий код в разделе о создании интерфейсов ([#Создание интерфейса](#создание-интерфейса)), за исключением того, что там код вызывал `runtime.convT2I32`, а здесь — `runtime.convT2E32`; тем не менее это должно выглядеть очень знакомо.

Оказывается, `runtime.convT2I32` и `runtime.convT2E32` входят в более широкое семейство функций, задача которых — создать экземпляр либо конкретного интерфейса, либо пустого интерфейса из скалярного значения (или, в качестве особых случаев, из строки или среза).  
Это семейство состоит из 10 символов, по одному на каждую комбинацию `(eface/iface, 16/32/64/string/slice)`:
```Go
// empty interface from scalar value
func convT2E16(t *_type, elem unsafe.Pointer) (e eface) {}
func convT2E32(t *_type, elem unsafe.Pointer) (e eface) {}
func convT2E64(t *_type, elem unsafe.Pointer) (e eface) {}
func convT2Estring(t *_type, elem unsafe.Pointer) (e eface) {}
func convT2Eslice(t *_type, elem unsafe.Pointer) (e eface) {}

// interface from scalar value
func convT2I16(tab *itab, elem unsafe.Pointer) (i iface) {}
func convT2I32(tab *itab, elem unsafe.Pointer) (i iface) {}
func convT2I64(tab *itab, elem unsafe.Pointer) (i iface) {}
func convT2Istring(tab *itab, elem unsafe.Pointer) (i iface) {}
func convT2Islice(tab *itab, elem unsafe.Pointer) (i iface) {}
```
(*Вы заметите, что функций `convT2E8` и `convT2I8` нет; это связано с оптимизацией компилятора, которую мы рассмотрим в конце этого раздела.*)

Все эти функции делают практически одно и то же, отличаясь лишь типом возвращаемого значения (`iface` или `eface`) и размером памяти, которую они выделяют в куче.  
Рассмотрим поближе, например, `runtime.convT2E32` ([src/runtime/iface.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/iface.go#L308-L325)):
```Go
func convT2E32(t *_type, elem unsafe.Pointer) (e eface) {
    /* ...omitted debug stuff... */
    var x unsafe.Pointer
    if *(*uint32)(elem) == 0 {
        x = unsafe.Pointer(&zeroVal[0])
    } else {
        x = mallocgc(4, t, false)
        *(*uint32)(x) = *(*uint32)(elem)
    }
    e._type = t
    e.data = x
    return
}
```

Функция инициализирует поле `_type` структуры `eface`, «переданной» вызывающей стороной (помните: возвращаемые значения выделяются вызывающей стороной в её собственном фрейме стека), значением `_type`, переданным в качестве первого параметра.  
Что касается поля `data` структуры `eface`, всё зависит от значения второго параметра `elem`:
- Если `elem` равен нулю, `e.data` инициализируется указателем на `runtime.zeroVal` — специальную глобальную переменную, определённую средой выполнения, которая представляет нулевое значение. Мы немного подробнее обсудим эту специальную переменную в следующем разделе.
- Если `elem` не равен нулю, функция выделяет 4 байта в куче (`x = mallocgc(4, t, false)`), инициализирует содержимое этих 4 байт значением, на которое указывает `elem` (`*(*uint32)(x) = *(*uint32)(elem)`), а затем помещает полученный указатель в `e.data`.

В данном случае `e._type` содержит адрес `type.uint32` (`LEAQ type.uint32(SB), AX`), который реализован стандартной библиотекой и адрес которого станет известен только при компоновке с этой стандартной библиотекой:
```Bash
$ go tool nm eface_scalar_test.o | grep 'type\.uint32'
         U type.uint32
```
(`U` означает, что символ не определён в этом объектном файле и будет (надеюсь) предоставлен другим объектом во время компоновки (в данном случае — стандартной библиотекой).)

**Шаг 2: Присваивание результата (часть 1)**

```Assembly
0x0078 MOVQ	"".&Eface+48(SP), DX
0x007d MOVQ	CX, (DX)		;; Eface._type = ret._type
```

Результат `runtime.convT2E32` присваивается нашей переменной `Eface`.. или нет?

На самом деле пока что только поле `_type` возвращённого значения присваивается `Eface._type`, поле `data` скопировать пока нельзя.

**Шаг 3: Присваивание результата (часть 2) или просьба к сборщику мусора сделать это**

```Assembly
0x0080 MOVL	runtime.writeBarrier(SB), CX
0x0086 LEAQ	8(DX), DI	;; Eface.data = ret.data (indirectly via runtime.gcWriteBarrier)
0x008a TESTL	CX, CX
0x008c JNE	148
0x008e MOVQ	AX, 8(DX)	;; Eface.data = ret.data (direct)
0x0092 JMP	46
0x0094 CALL	runtime.gcWriteBarrier(SB)
0x0099 JMP	46
```

Кажущаяся сложность этой последней части — побочный эффект присваивания указателя `data` возвращённого `eface` в `Eface.data`: поскольку мы изменяем граф памяти нашей программы (т.е. какая часть памяти содержит ссылки на какую), нам, возможно, придётся уведомить сборщик мусора об этом изменении — на случай, если в данный момент в фоне выполняется сборка мусора.

Это называется барьером записи (write barrier) и является прямым следствием *конкурентного* сборщика мусора Go.  
Не волнуйтесь, если пока это звучит немного туманно; следующая глава этой книги предложит подробный обзор сборки мусора в Go.  
Пока достаточно запомнить, что когда мы видим ассемблерный код, вызывающий `runtime.gcWriteBarrier`, это связано с манипуляциями указателями и уведомлением сборщика мусора.

В общем, этот последний фрагмент кода может сделать одно из двух:
- Если барьер записи в данный момент неактивен, он присваивает `ret.data` в `Eface.data` (`MOVQ AX, 8(DX)`).
- Если барьер записи активен, он вежливо просит сборщик мусора выполнить присваивание за нас  
(`LEAQ 8(DX), DI` + `CALL runtime.gcWriteBarrier(SB)`).

(*И снова: постарайтесь пока не слишком об этом беспокоиться.*)

Вуаля, у нас есть законченный интерфейс, содержащий простой скалярный тип (`uint32`).

**Итог**

Хотя помещение скалярного значения в интерфейс на практике происходит не так часто, это может быть дорогостоящей операцией по разным причинам, поэтому важно знать о стоящем за ней механизме.

Кстати о стоимости: мы упоминали, что компилятор реализует различные трюки, позволяющие избежать выделения памяти в некоторых конкретных ситуациях; завершим этот раздел кратким обзором 3 таких трюков.

**Трюк с интерфейсами 1: значения размером в байт**

Рассмотрим этот бенчмарк, который создаёт экземпляр `eface<uint8>` ([eface_scalar_test.go](./eface_scalar_test.go)):
```Go
func BenchmarkEfaceScalar(b *testing.B) {
    b.Run("eface8", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            // LEAQ    type.uint8(SB), BX
            // MOVQ    BX, (CX)
            // MOVBLZX AL, SI
            // LEAQ    runtime.staticbytes(SB), R8
            // ADDQ    R8, SI
            // MOVL    runtime.writeBarrier(SB), R9
            // LEAQ    8(CX), DI
            // TESTL   R9, R9
            // JNE     100
            // MOVQ    SI, 8(CX)
            // JMP     40
            // MOVQ    AX, R9
            // MOVQ    SI, AX
            // CALL    runtime.gcWriteBarrier(SB)
            // MOVQ    R9, AX
            // JMP     40
            Eface = uint8(i)
        }
    })
}
```
```Bash
$ go test -benchmem -bench=BenchmarkEfaceScalar/eface8 ./eface_scalar_test.go
BenchmarkEfaceScalar/eface8-8         	2000000000	   0.88 ns/op	  0 B/op     0 allocs/op
```

Мы замечаем, что в случае значения размером в байт компилятор избегает вызова `runtime.convT2E`/`runtime.convT2I` и связанного с ним выделения в куче, а вместо этого переиспользует адрес глобальной переменной, предоставляемой средой выполнения, которая уже содержит нужное нам 1-байтовое значение: `LEAQ    runtime.staticbytes(SB), R8`.

`runtime.staticbytes` можно найти в [src/runtime/iface.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/iface.go#L619-L653), и выглядит она так:
```Go
// staticbytes is used to avoid convT2E for byte-sized values.
var staticbytes = [...]byte{
    0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0a, 0x0b, 0x0c, 0x0d, 0x0e, 0x0f,
    0x10, 0x11, 0x12, 0x13, 0x14, 0x15, 0x16, 0x17, 0x18, 0x19, 0x1a, 0x1b, 0x1c, 0x1d, 0x1e, 0x1f,
    0x20, 0x21, 0x22, 0x23, 0x24, 0x25, 0x26, 0x27, 0x28, 0x29, 0x2a, 0x2b, 0x2c, 0x2d, 0x2e, 0x2f,
    0x30, 0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38, 0x39, 0x3a, 0x3b, 0x3c, 0x3d, 0x3e, 0x3f,
    0x40, 0x41, 0x42, 0x43, 0x44, 0x45, 0x46, 0x47, 0x48, 0x49, 0x4a, 0x4b, 0x4c, 0x4d, 0x4e, 0x4f,
    0x50, 0x51, 0x52, 0x53, 0x54, 0x55, 0x56, 0x57, 0x58, 0x59, 0x5a, 0x5b, 0x5c, 0x5d, 0x5e, 0x5f,
    0x60, 0x61, 0x62, 0x63, 0x64, 0x65, 0x66, 0x67, 0x68, 0x69, 0x6a, 0x6b, 0x6c, 0x6d, 0x6e, 0x6f,
    0x70, 0x71, 0x72, 0x73, 0x74, 0x75, 0x76, 0x77, 0x78, 0x79, 0x7a, 0x7b, 0x7c, 0x7d, 0x7e, 0x7f,
    0x80, 0x81, 0x82, 0x83, 0x84, 0x85, 0x86, 0x87, 0x88, 0x89, 0x8a, 0x8b, 0x8c, 0x8d, 0x8e, 0x8f,
    0x90, 0x91, 0x92, 0x93, 0x94, 0x95, 0x96, 0x97, 0x98, 0x99, 0x9a, 0x9b, 0x9c, 0x9d, 0x9e, 0x9f,
    0xa0, 0xa1, 0xa2, 0xa3, 0xa4, 0xa5, 0xa6, 0xa7, 0xa8, 0xa9, 0xaa, 0xab, 0xac, 0xad, 0xae, 0xaf,
    0xb0, 0xb1, 0xb2, 0xb3, 0xb4, 0xb5, 0xb6, 0xb7, 0xb8, 0xb9, 0xba, 0xbb, 0xbc, 0xbd, 0xbe, 0xbf,
    0xc0, 0xc1, 0xc2, 0xc3, 0xc4, 0xc5, 0xc6, 0xc7, 0xc8, 0xc9, 0xca, 0xcb, 0xcc, 0xcd, 0xce, 0xcf,
    0xd0, 0xd1, 0xd2, 0xd3, 0xd4, 0xd5, 0xd6, 0xd7, 0xd8, 0xd9, 0xda, 0xdb, 0xdc, 0xdd, 0xde, 0xdf,
    0xe0, 0xe1, 0xe2, 0xe3, 0xe4, 0xe5, 0xe6, 0xe7, 0xe8, 0xe9, 0xea, 0xeb, 0xec, 0xed, 0xee, 0xef,
    0xf0, 0xf1, 0xf2, 0xf3, 0xf4, 0xf5, 0xf6, 0xf7, 0xf8, 0xf9, 0xfa, 0xfb, 0xfc, 0xfd, 0xfe, 0xff,
}
```
Используя правильное смещение в этом массиве, компилятор может эффективно избежать дополнительного выделения в куче и при этом ссылаться на любое значение, представимое одним байтом.

Но что-то здесь не так.. заметили?  
Сгенерированный код всё ещё содержит весь механизм, связанный с барьером записи, хотя указатель, которым мы манипулируем, содержит адрес глобальной переменной, время жизни которой и так совпадает со временем жизни всей программы.  
Т.е. `runtime.staticbytes` никогда не может быть собрана сборщиком мусора, независимо от того, какая часть памяти содержит на неё ссылку, поэтому в данном случае нам не должно приходиться платить за накладные расходы барьера записи.

**Трюк с интерфейсами 2: статический вывод**

Рассмотрим этот бенчмарк, который создаёт экземпляр `eface<uint64>` из значения, известного во время компиляции ([eface_scalar_test.go](./eface_scalar_test.go)):
```Go
func BenchmarkEfaceScalar(b *testing.B) {
    b.Run("eface-static", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            // LEAQ  type.uint64(SB), BX
            // MOVQ  BX, (CX)
            // MOVL  runtime.writeBarrier(SB), SI
            // LEAQ  8(CX), DI
            // TESTL SI, SI
            // JNE   92
            // LEAQ  "".statictmp_0(SB), SI
            // MOVQ  SI, 8(CX)
            // JMP   40
            // MOVQ  AX, SI
            // LEAQ  "".statictmp_0(SB), AX
            // CALL  runtime.gcWriteBarrier(SB)
            // MOVQ  SI, AX
            // LEAQ  "".statictmp_0(SB), SI
            // JMP   40
            Eface = uint64(42)
        }
    })
}
```
```Bash
$ go test -benchmem -bench=BenchmarkEfaceScalar/eface-static ./eface_scalar_test.go
BenchmarkEfaceScalar/eface-static-8    	2000000000	   0.81 ns/op	  0 B/op     0 allocs/op
```

Из сгенерированного ассемблера видно, что компилятор полностью убирает вызов `runtime.convT2E64` и вместо этого напрямую конструирует пустой интерфейс, загружая адрес автоматически сгенерированной глобальной переменной, которая уже содержит нужное нам значение: `LEAQ "".statictmp_0(SB), SI` (обратите внимание на часть `(SB)`, указывающую на глобальную переменную).

Мы можем лучше увидеть, что происходит, с помощью скрипта, который мы набросали ранее: `dump_sym.sh`.
```Bash
$ GOOS=linux GOARCH=amd64 go tool compile eface_scalar_test.go
$ GOOS=linux GOARCH=amd64 go tool link -o eface_scalar_test.bin eface_scalar_test.o
$ ./dump_sym.sh eface_scalar_test.bin .rodata main.statictmp_0
.rodata file-offset: 655360
.rodata VMA: 4849664
main.statictmp_0 VMA: 5145768
main.statictmp_0 SIZE: 8

0000000 002a 0000 0000 0000                    
0000008
```
Как и ожидалось, `main.statictmp_0` — это 8-байтовая переменная со значением `0x000000000000002a`, т.е. `$42`.

**Трюк с интерфейсами 3: нулевые значения**

Для этого последнего трюка рассмотрим следующий бенчмарк, который создаёт экземпляр `eface<uint32>` из нулевого значения ([eface_scalar_test.go](./eface_scalar_test.go)):
```Go
func BenchmarkEfaceScalar(b *testing.B) {
    b.Run("eface-zeroval", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            // MOVL  $0, ""..autotmp_3+36(SP)
            // LEAQ  type.uint32(SB), AX
            // MOVQ  AX, (SP)
            // LEAQ  ""..autotmp_3+36(SP), CX
            // MOVQ  CX, 8(SP)
            // CALL  runtime.convT2E32(SB)
            // MOVQ  16(SP), AX
            // MOVQ  24(SP), CX
            // MOVQ  "".&Eface+48(SP), DX
            // MOVQ  AX, (DX)
            // MOVL  runtime.writeBarrier(SB), AX
            // LEAQ  8(DX), DI
            // TESTL AX, AX
            // JNE   152
            // MOVQ  CX, 8(DX)
            // JMP   46
            // MOVQ  CX, AX
            // CALL  runtime.gcWriteBarrier(SB)
            // JMP   46
            Eface = uint32(i - i) // outsmart the compiler (avoid static inference)
        }
    })
}
```
```Bash
$ go test -benchmem -bench=BenchmarkEfaceScalar/eface-zero ./eface_scalar_test.go
BenchmarkEfaceScalar/eface-zeroval-8  	 500000000	   3.14 ns/op	  0 B/op     0 allocs/op
```

Во-первых, обратите внимание, что мы используем `uint32(i - i)` вместо `uint32(0)`, чтобы компилятор не прибег к оптимизации #2 (статическому выводу).  
(*Конечно, мы могли бы просто объявить глобальную нулевую переменную, и компилятор тоже был бы вынужден пойти консервативным путём.. но, опять же, мы здесь пытаемся немного развлечься. Не будьте занудой.*)  
Сгенерированный код теперь выглядит в точности как обычный случай с выделением памяти.. и всё же выделения не происходит. Что происходит?

Как мы упоминали ранее, когда разбирали `runtime.convT2E32`, выделение здесь можно убрать с помощью трюка, похожего на #1 (значения размером в байт): когда какому-то коду нужно сослаться на переменную, содержащую нулевое значение, компилятор просто даёт ему адрес глобальной переменной, предоставляемой средой выполнения, значение которой всегда равно нулю.  
Подобно `runtime.staticbytes`, эту переменную можно найти в коде среды выполнения ([src/runtime/hashmap.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/hashmap.go#L1248-L1249)):
```Go
const maxZero = 1024 // must match value in ../cmd/compile/internal/gc/walk.go
var zeroVal [maxZero]byte
```

На этом наш небольшой обзор оптимизаций заканчивается.  
Завершим этот раздел сводкой всех бенчмарков, которые мы только что рассмотрели:
```Bash
$ go test -benchmem -bench=. ./eface_scalar_test.go
BenchmarkEfaceScalar/uint32-8         	2000000000	   0.54 ns/op	  0 B/op     0 allocs/op
BenchmarkEfaceScalar/eface32-8        	 100000000	   12.3 ns/op	  4 B/op     1 allocs/op
BenchmarkEfaceScalar/eface8-8         	2000000000	   0.88 ns/op	  0 B/op     0 allocs/op
BenchmarkEfaceScalar/eface-zeroval-8  	 500000000	   3.14 ns/op	  0 B/op     0 allocs/op
BenchmarkEfaceScalar/eface-static-8    	2000000000	   0.81 ns/op	  0 B/op     0 allocs/op
```

### Пара слов о нулевых значениях

Как мы только что увидели, семейство функций `runtime.convT2*` избегает выделения в куче, когда данные, которые будет хранить результирующий интерфейс, ссылаются на нулевое значение.  
Эта оптимизация не является специфичной для интерфейсов и на самом деле является частью более широких усилий среды выполнения Go: когда нужен указатель на нулевое значение, лишних выделений избегают, беря адрес специальной, всегда нулевой переменной, предоставляемой средой выполнения.

Мы можем подтвердить это простой программой ([zeroval.go](./zeroval.go)):
```Go
//go:linkname zeroVal runtime.zeroVal
var zeroVal uintptr

type eface struct{ _type, data unsafe.Pointer }

func main() {
    x := 42
    var i interface{} = x - x // outsmart the compiler (avoid static inference)

    fmt.Printf("zeroVal = %p\n", &zeroVal)
    fmt.Printf("      i = %p\n", ((*eface)(unsafe.Pointer(&i))).data)
}
```
```Bash
$ go run zeroval.go
zeroVal = 0x5458e0
      i = 0x5458e0
```
Как и ожидалось.

Обратите внимание на директиву `//go:linkname`, которая позволяет нам сослаться на внешний символ:
> The //go:linkname directive instructs the compiler to use “importpath.name” as the object file symbol name for the variable or function declared as “localname” in the source code. Because this directive can subvert the type system and package modularity, it is only enabled in files that have imported "unsafe".

Директива //go:linkname указывает компилятору использовать “importpath.name” в качестве имени символа в объектном файле для переменной или функции, объявленной в исходном коде как “localname”. Поскольку эта директива может подорвать систему типов и модульность пакетов, она разрешена только в файлах, импортировавших "unsafe".

### Отступление о переменных нулевого размера

Подобно нулевым значениям, очень распространённый трюк в программах на Go — полагаться на то, что создание объекта размером 0 (например, `struct{}{}`) не приводит к выделению памяти.  
Официальная спецификация Go (ссылка в конце этой главы) заканчивается примечанием, которое объясняет это:
> A struct or array type has size zero if it contains no fields (or elements, respectively) that have a size greater than zero.
> Two distinct zero-size variables may have the same address in memory.

Тип структуры или массива имеет нулевой размер, если он не содержит полей (или, соответственно, элементов) с размером больше нуля.
Две различные переменные нулевого размера могут иметь один и тот же адрес в памяти.

Слово «могут» в «могут иметь один и тот же адрес в памяти» подразумевает, что компилятор не гарантирует этого, хотя так было всегда и так остаётся в текущей реализации официального компилятора Go (`gc`).

Как обычно, мы можем подтвердить это простой программой ([zerobase.go](./zerobase.go)):
```Go
func main() {
    var s struct{}
    var a [42]struct{}

    fmt.Printf("s = % p\n", &s)
    fmt.Printf("a = % p\n", &a)
}
```
```Bash
$ go run zerobase.go
s = 0x546fa8
a = 0x546fa8
```

Если мы хотим узнать, что скрывается за этим адресом, можно просто заглянуть внутрь бинарного файла:
```Bash
$ go build -o zerobase.bin zerobase.go && objdump -t zerobase.bin | grep 546fa8
0000000000546fa8 g     O .noptrbss	0000000000000008 runtime.zerobase
```
Остаётся лишь найти эту переменную `runtime.zerobase` в исходном коде среды выполнения ([src/runtime/malloc.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/malloc.go#L516-L517)):
```Go
// base address for all 0-byte allocations
var zerobase uintptr
```

А если мы хотим быть совсем-совсем уверены:
```Go
//go:linkname zerobase runtime.zerobase
var zerobase uintptr

func main() {
    var s struct{}
    var a [42]struct{}

    fmt.Printf("zerobase = %p\n", &zerobase)
    fmt.Printf("       s = %p\n", &s)
    fmt.Printf("       a = %p\n", &a)
}
```
```Bash
$ go run zerobase.go
zerobase = 0x546fa8
       s = 0x546fa8
       a = 0x546fa8
```

## Композиция интерфейсов

В композиции интерфейсов действительно нет ничего особенного, это всего лишь синтаксический сахар, предоставляемый компилятором.

Рассмотрим следующую программу ([compound_interface.go](./compound_interface.go)):
```Go
type Adder interface{ Add(a, b int32) int32 }
type Subber interface{ Sub(a, b int32) int32 }
type Mather interface {
    Adder
    Subber
}

type Calculator struct{ id int32 }
func (c *Calculator) Add(a, b int32) int32 { return a + b }
func (c *Calculator) Sub(a, b int32) int32 { return a - b }

func main() {
    calc := Calculator{id: 6754}
    var m Mather = &calc
    m.Sub(10, 32)
}
```

Как обычно, компилятор генерирует соответствующую `itab` для `iface<Mather, *Calculator>`:
```Bash
$ GOOS=linux GOARCH=amd64 go tool compile -S compound_interface.go | \
  grep -A 7 '^go.itab.\*"".Calculator,"".Mather'
go.itab.*"".Calculator,"".Mather SRODATA dupok size=40
    0x0000 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
    0x0010 5e 33 ca c8 00 00 00 00 00 00 00 00 00 00 00 00  ^3..............
    0x0020 00 00 00 00 00 00 00 00                          ........
    rel 0+8 t=1 type."".Mather+0
    rel 8+8 t=1 type.*"".Calculator+0
    rel 24+8 t=1 "".(*Calculator).Add+0
    rel 32+8 t=1 "".(*Calculator).Sub+0
```
Из директив перемещения видно, что виртуальная таблица, сгенерированная компилятором, содержит как методы `Adder`, так и методы, принадлежащие `Subber`, как мы и ожидали:
```
rel 24+8 t=1 "".(*Calculator).Add+0
rel 32+8 t=1 "".(*Calculator).Sub+0
```

Как мы и говорили, в композиции интерфейсов нет никакого секретного ингредиента.

Попутно отметим, что эта небольшая программа демонстрирует то, чего мы до сих пор не видели: поскольку сгенерированная `itab` специально предназначена для *указателя на* `Constructor`, а не для конкретного значения, это отражается как в имени её символа (`go.itab.*"".Calculator,"".Mather`), так и во встроенном в неё `_type` (`type.*"".Calculator`).  
Это согласуется с семантикой, используемой для именования символов методов, которую мы видели в начале этой главы.

## Утверждения

Завершим эту главу рассмотрением утверждений типа (type assertions) — как с точки зрения реализации, так и с точки зрения стоимости.

### Утверждения типа

Рассмотрим эту короткую программу ([eface_to_type.go](./eface_to_type.go)):
```Go
var j uint32
var Eface interface{} // outsmart compiler (avoid static inference)

func assertion() {
    i := uint64(42)
    Eface = i
    j = Eface.(uint32)
}
```

Вот аннотированный ассемблерный листинг для `j = Eface.(uint32)`:
```Assembly
0x0065 00101 MOVQ	"".Eface(SB), AX		;; AX = Eface._type
0x006c 00108 MOVQ	"".Eface+8(SB), CX		;; CX = Eface.data
0x0073 00115 LEAQ	type.uint32(SB), DX		;; DX = type.uint32
0x007a 00122 CMPQ	AX, DX				;; Eface._type == type.uint32 ?
0x007d 00125 JNE	162				;; no? panic our way outta here
0x007f 00127 MOVL	(CX), AX			;; AX = *Eface.data
0x0081 00129 MOVL	AX, "".j(SB)			;; j = AX = *Eface.data
;; exit
0x0087 00135 MOVQ	40(SP), BP
0x008c 00140 ADDQ	$48, SP
0x0090 00144 RET
;; panic: interface conversion: <iface> is <have>, not <want>
0x00a2 00162 MOVQ	AX, (SP)			;; have: Eface._type
0x00a6 00166 MOVQ	DX, 8(SP)			;; want: type.uint32
0x00ab 00171 LEAQ	type.interface {}(SB), AX	;; AX = type.interface{} (eface)
0x00b2 00178 MOVQ	AX, 16(SP)			;; iface: AX
0x00b7 00183 CALL	runtime.panicdottypeE(SB)	;; func panicdottypeE(have, want, iface *_type)
0x00bc 00188 UNDEF
0x00be 00190 NOP
```

Ничего удивительного: код сравнивает адрес, хранящийся в `Eface._type`, с адресом `type.uint32`, который, как мы видели ранее, является глобальным символом, предоставляемым стандартной библиотекой и содержащим структуру `_type`, описывающую `uint32`.  
Если указатели `_type` совпадают, всё хорошо, и мы можем присвоить `*Eface.data` в `j`; в противном случае мы вызываем `runtime.panicdottypeE`, чтобы выбросить панику с сообщением, точно описывающим несоответствие.

`runtime.panicdottypeE` — _очень_ простая функция, которая делает не больше, чем от неё ожидаешь ([src/runtime/iface.go](https://github.com/golang/go/blob/bf86aec25972f3a100c3aa58a6abcbcc35bdea49/src/runtime/iface.go#L235-L245)):
```Go
// panicdottypeE is called when doing an e.(T) conversion and the conversion fails.
// have = the dynamic type we have.
// want = the static type we're trying to convert to.
// iface = the static type we're converting from.
func panicdottypeE(have, want, iface *_type) {
    haveString := ""
    if have != nil {
        haveString = have.string()
    }
    panic(&TypeAssertionError{iface.string(), haveString, want.string(), ""})
}
```

**А что с производительностью?**

Что ж, посмотрим, что у нас тут: несколько `MOV` из основной памяти, *очень* предсказуемое ветвление и, наконец, разыменование указателя (`j = *Eface.data`) (которое здесь только потому, что мы изначально инициализировали наш интерфейс конкретным значением, иначе мы могли бы просто скопировать указатель `Eface.data` напрямую).

Это, честно говоря, даже не стоит микробенчмаркинга.  
Подобно накладным расходам на динамическую диспетчеризацию, которые мы измеряли ранее, это само по себе, в теории, почти бесплатно. Сколько это будет стоить вам на практике, скорее всего, будет зависеть от того, как спроектирован ваш путь выполнения кода с точки зрения дружественности к кешу и т.п.  
В любом случае простой микробенчмарк здесь, вероятно, был бы слишком искажён, чтобы сказать нам что-то полезное.

В итоге мы приходим к всё тому же старому совету: проводите измерения для вашего конкретного случая, проверяйте счётчики производительности процессора и определяйте, оказывает ли это заметное влияние на ваш горячий путь.  
Может быть, да. Может быть, нет. Скорее всего, нет.

### Переключатели типа

Переключатели типа (type switches), конечно, немного хитрее. Рассмотрим следующий код ([eface_to_type.go](./eface_to_type.go)):
```Go
var j uint32
var Eface interface{} // outsmart compiler (avoid static inference)

func typeSwitch() {
    i := uint32(42)
    Eface = i
    switch v := Eface.(type) {
    case uint16:
        j = uint32(v)
    case uint32:
        j = v
    }
}
```

Этот довольно простой оператор type switch транслируется в следующий ассемблер (с аннотациями):
```Assembly
;; switch v := Eface.(type)
0x0065 00101 MOVQ	"".Eface(SB), AX	;; AX = Eface._type
0x006c 00108 MOVQ	"".Eface+8(SB), CX	;; CX = Eface.data
0x0073 00115 TESTQ	AX, AX			;; Eface._type == nil ?
0x0076 00118 JEQ	153			;; yes? exit the switch
0x0078 00120 MOVL	16(AX), DX		;; DX = Eface.type._hash
;; case uint32
0x007b 00123 CMPL	DX, $-800397251		;; Eface.type._hash == type.uint32.hash ?
0x0081 00129 JNE	163			;; no? go to next case (uint16)
0x0083 00131 LEAQ	type.uint32(SB), BX	;; BX = type.uint32
0x008a 00138 CMPQ	BX, AX			;; type.uint32 == Eface._type ? (hash collision?)
0x008d 00141 JNE	206			;; no? clear BX and go to next case (uint16)
0x008f 00143 MOVL	(CX), BX		;; BX = *Eface.data
0x0091 00145 JNE	163			;; landsite for indirect jump starting at 0x00d3
0x0093 00147 MOVL	BX, "".j(SB)		;; j = BX = *Eface.data
;; exit
0x0099 00153 MOVQ	40(SP), BP
0x009e 00158 ADDQ	$48, SP
0x00a2 00162 RET
;; case uint16
0x00a3 00163 CMPL	DX, $-269349216		;; Eface.type._hash == type.uint16.hash ?
0x00a9 00169 JNE	153			;; no? exit the switch
0x00ab 00171 LEAQ	type.uint16(SB), DX	;; DX = type.uint16
0x00b2 00178 CMPQ	DX, AX			;; type.uint16 == Eface._type ? (hash collision?)
0x00b5 00181 JNE	199			;; no? clear AX and exit the switch
0x00b7 00183 MOVWLZX	(CX), AX		;; AX = uint16(*Eface.data)
0x00ba 00186 JNE	153			;; landsite for indirect jump starting at 0x00cc
0x00bc 00188 MOVWLZX	AX, AX			;; AX = uint16(AX) (redundant)
0x00bf 00191 MOVL	AX, "".j(SB)		;; j = AX = *Eface.data
0x00c5 00197 JMP	153			;; we're done, exit the switch
;; indirect jump table
0x00c7 00199 MOVL	$0, AX			;; AX = $0
0x00cc 00204 JMP	186			;; indirect jump to 153 (exit)
0x00ce 00206 MOVL	$0, BX			;; BX = $0
0x00d3 00211 JMP	145			;; indirect jump to 163 (case uint16)
```

И снова, если вы внимательно пройдёте по сгенерированному коду и аккуратно прочитаете соответствующие аннотации, то обнаружите, что никакой чёрной магии там нет.  
Поток управления поначалу может выглядеть немного запутанным, так как он много прыгает туда-сюда, но в остальном это довольно точное воспроизведение исходного кода на Go.

Тем не менее, стоит отметить несколько интересных моментов.

**Замечание 1: Структура**

Во-первых, обратите внимание на общую структуру сгенерированного кода, которая довольно точно соответствует исходному оператору switch:
1. Мы находим начальный блок инструкций, который загружает `_type` интересующей нас переменной и на всякий случай проверяет указатели на `nil`.
1. Затем идут N логических блоков, каждый из которых соответствует одному из случаев (case), описанных в исходном операторе switch.
1. И наконец, последний блок определяет своего рода таблицу косвенных переходов, которая позволяет потоку управления переходить от одного случая к следующему, при этом корректно сбрасывая «грязные» регистры по пути.

Хотя второй пункт задним числом очевиден, он довольно важен, поскольку подразумевает, что количество инструкций, генерируемых оператором type switch, зависит исключительно от количества описанных в нём случаев.  
На практике это может привести к неожиданным проблемам с производительностью, так как, например, огромный оператор type switch с большим количеством случаев может сгенерировать тонну инструкций и в итоге вытеснять данные из кеша L1i, если используется не на том пути.

Ещё один интересный факт, касающийся структуры нашего простого оператора switch выше, — порядок, в котором случаи расположены в сгенерированном коде. В нашем исходном коде на Go сначала шёл `case uint16`, а за ним `case uint32`. Однако в ассемблере, сгенерированном компилятором, их порядок поменялся: теперь первым идёт `case uint32`, а вторым — `case uint16`.  
То, что эта перестановка в данном конкретном случае оказалась нам на руку, — не более чем удача, насколько я могу судить. На самом деле, если вы потратите время на эксперименты с переключателями типа, особенно с более чем двумя случаями, вы обнаружите, что компилятор всегда перемешивает случаи, используя какие-то детерминированные эвристики.  
Что это за эвристики, я не знаю (но, как всегда, буду рад узнать, если знаете вы).

**Замечание 2: O(n)**

Во-вторых, обратите внимание, как поток управления вслепую переходит от одного случая к следующему, пока не попадёт на тот, который вычисляется в true, или пока наконец не достигнет конца оператора switch.

И снова, хотя это очевидно, если остановиться и подумать («а как ещё это могло бы работать?»), это легко упустить из виду, рассуждая на более высоком уровне. На практике это означает, что стоимость вычисления оператора type switch растёт линейно с количеством его случаев: это `O(n)`.  
Аналогично, вычисление оператора type switch с N случаями фактически имеет ту же временную сложность, что и вычисление N утверждений типа. Как мы и говорили, никакой магии здесь нет.

Это легко подтвердить парой бенчмарков ([eface_to_type_test.go](./eface_to_type_test.go)):
```Go
var j uint32
var eface interface{} = uint32(42)

func BenchmarkEfaceToType(b *testing.B) {
    b.Run("switch-small", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            switch v := eface.(type) {
            case int8:
                j = uint32(v)
            case int16:
                j = uint32(v)
            default:
                j = v.(uint32)
            }
        }
    })
    b.Run("switch-big", func(b *testing.B) {
        for i := 0; i < b.N; i++ {
            switch v := eface.(type) {
            case int8:
                j = uint32(v)
            case int16:
                j = uint32(v)
            case int32:
                j = uint32(v)
            case int64:
                j = uint32(v)
            case uint8:
                j = uint32(v)
            case uint16:
                j = uint32(v)
            case uint64:
                j = uint32(v)
            default:
                j = v.(uint32)
            }
        }
    })
}
```
```Bash
benchstat <(go test -benchtime=1s -bench=. -count=3 ./eface_to_type_test.go)
name                        time/op
EfaceToType/switch-small-8  1.91ns ± 2%
EfaceToType/switch-big-8    3.52ns ± 1%
```
Со всеми своими дополнительными случаями второй type switch действительно выполняется почти вдвое дольше за итерацию.

В качестве интересного упражнения для читателя попробуйте добавить `case uint32` в любой из бенчмарков выше (в любое место), и вы увидите, как их производительность резко улучшится:
```Bash
benchstat <(go test -benchtime=1s -bench=. -count=3 ./eface_to_type_test.go)
name                        time/op
EfaceToType/switch-small-8  1.63ns ± 1%
EfaceToType/switch-big-8    2.17ns ± 1%
```
Используя все инструменты и знания, собранные в этой главе, вы должны суметь объяснить причины этих цифр. Удачи!

**Замечание 3: Хеши типов и сравнение указателей**

Наконец, обратите внимание, что сравнение типов в каждом случае всегда выполняется в два этапа:
1. Сравниваются хеши типов (`_type.hash`), а затем,
2. если они совпадают, напрямую сравниваются соответствующие адреса в памяти каждого указателя `_type`.

Поскольку каждая структура `_type` генерируется компилятором один раз и хранится в глобальной переменной в секции `.rodata`, гарантируется, что каждому типу присваивается уникальный адрес на всё время жизни программы.

В этом контексте имеет смысл выполнять это дополнительное сравнение указателей, чтобы убедиться, что успешное совпадение не было просто результатом коллизии хешей.. но тогда возникает очевидный вопрос: почему бы просто не сравнивать указатели напрямую с самого начала и не отказаться от понятия хешей типов вообще? Тем более что простые утверждения типа, как мы видели ранее, вообще не используют хеши типов.  
Ответ: я не имею ни малейшего понятия и, конечно, был бы рад, если бы кто-то меня просветил. Как всегда, не стесняйтесь открыть issue, если знаете больше.

Кстати о хешах типов: как мы узнали, что `$-800397251` соответствует `type.uint32.hash`, а `$-269349216` — `type.uint16.hash`, спросите вы? Конечно же, трудным путём ([eface_type_hash.go](./eface_type_hash.go)):
```Go
// simplified definitions of runtime's eface & _type types
type eface struct {
    _type *_type
    data  unsafe.Pointer
}
type _type struct {
    size    uintptr
    ptrdata uintptr
    hash    uint32
    /* omitted lotta fields */
}

var Eface interface{}
func main() {
    Eface = uint32(42)
    fmt.Printf("eface<uint32>._type.hash = %d\n",
        int32((*eface)(unsafe.Pointer(&Eface))._type.hash))

    Eface = uint16(42)
    fmt.Printf("eface<uint16>._type.hash = %d\n",
        int32((*eface)(unsafe.Pointer(&Eface))._type.hash))
}
```
```
$ go run eface_type_hash.go
eface<uint32>._type.hash = -800397251
eface<uint16>._type.hash = -269349216
```

## Заключение

Вот и всё об интерфейсах.

Надеюсь, эта глава дала вам большинство ответов, которые вы искали относительно интерфейсов и их внутреннего устройства. А главное, она должна была снабдить вас всеми необходимыми инструментами и навыками, чтобы копать дальше, когда вам это понадобится.

Если у вас есть вопросы или предложения, не стесняйтесь открыть issue с префиксом `chapter2:`!

## Ссылки

- [[Официально] Go 1.1 Function Calls](https://docs.google.com/document/d/1bMwCey-gmqZVTpRax-ESeVuZGmjwbocYs1iHplK-cjo/pub)
- [[Официально] The Go Programming Language Specification](https://golang.org/ref/spec)
- [The Gold linker by Ian Lance Taylor](https://lwn.net/Articles/276782/)
- [ELF: a linux executable walkthrough](https://i.imgur.com/EL7lT1i.png)
- [VMA vs LMA?](https://www.embeddedrelated.com/showthread/comp.arch.embedded/77071-1.php)
- [In C++ why and how are virtual functions slower?](https://softwareengineering.stackexchange.com/questions/191637/in-c-why-and-how-are-virtual-functions-slower)
- [The cost of dynamic (virtual calls) vs. static (CRTP) dispatch in C++](https://eli.thegreenplace.net/2013/12/05/the-cost-of-dynamic-virtual-calls-vs-static-crtp-dispatch-in-c)
- [Why is it faster to process a sorted array than an unsorted array?](https://stackoverflow.com/a/11227902)
- [Is accessing data in the heap faster than from the stack?](https://stackoverflow.com/a/24057744)
- [CPU cache](https://en.wikipedia.org/wiki/CPU_cache)
- [CppCon 2014: Mike Acton "Data-Oriented Design and C++"](https://www.youtube.com/watch?v=rX0ItVEVjHc)
- [CppCon 2017: Chandler Carruth "Going Nowhere Faster"](https://www.youtube.com/watch?v=2EWejmkKlxs)
- [What is the difference between MOV and LEA?](https://stackoverflow.com/a/1699778)
- [Issue #24631 (golang/go): *testing: don't truncate allocs/op*](https://github.com/golang/go/issues/24631)
