
// import package
use std::io

// function
fn main() {
    // variable
    let i1 = 1;
    let i2: u8 = 1;
    let mut i3 = 1;

    // the following is memory safety
    // ownership
    // references
    // slice
    let hellp = &s[0..5];
}

fn func_slice(s: &String) -> &String {
    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[..i];
        }
    }
    &s[..]
}

fn func1_condition_func() -> u8{
    let i: u8 = loop {
        break 9;
    };

    if true { // just for bool

    } else if bool {

        return 1;
    }

    while true {

    }

    // return
    1
}

struct User {
    email: String,
    username: String,
    active: bool,
    sign_in_count: int,
}

let user = User {
    email: String::from("ooxx@qq.com"),
    username: String::from("name"),
    active: true,
    sign_in_count: 1,
};

let user2 = User {
    emaiL: String::from("tt@qq.com"),
    ..user
};

struct Color(i32, i32, i32);
let black = Color(0, 0, 0);

struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self. height
    }
}

## 6 枚举和类型匹配

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

impl Message {
    fn call(&self) {
        /* do something */
    }
}

enum Option<T> {
    Some(T),
    None,
}

match option {
    None => 1,
    Some(s) => { println!("this is debug {}", s); 2 },
    _ => -1, // all other
}

if let Some(1) = option {
    println!("");
} else { // can ignore
    println!("else");
}

## 7 工程管理Package,Crates and Modules

Package: Cargo
Creates: a tree of modules
Modules and use: control
Paths: A way of naming an item(struct, function or module)

* module定义:

```rust
// root module is a implicit module that named create
mod front_of_house {
    mod hosting {
        /* enum, function, struct, constant, trait */
        fn fff() {
        }
        pub struct Breakfase {
            pub toast: String,
            season_fruit: String,
        }
    }
    pub mod serving {
        pub fn add_to_waitlist{
            super::hosting::fff(); // super like filesystem with the .. syntax
        }
    }

    fn eat_at_restaurant() {
        serving::add_to_waitlist();
        hosting::fff(); // in same module, so can call it
    }

}


// 默认是private，暴露需要加前缀pub
// crate::front_of_house::serving::add_to_waitlist();
// add_to_waitlist的path是/front_of_house/serving/add_to_waitlist
```
* use 语法

[pub ]use module_path [as other_name];

mod module_name; //前置申明导入其他文件的module


Cargo.toml文件中`[dependencies]\nrand = "0.5.5"`rand作为依赖告诉Cargo从crates.io下载rand的package

## 8 容器库
redundant
Vec<T>
String // utf8, Vec<u8>
HashMap<K, V>

## 9 Error Handling

* 可恢复

enum Resual<T, E> {
    Ok(T),
    Err(E),
}

* 不可恢复

panic!

## 10 type, trait, lifetime

```
pub trait Summary {
    fn summarize(&self) -> String;
}

impl<> Summary<> for User {

}

pub fn notify(item: impl Summary) {
    item.summarize();
}

pub fn notify<T: Summary + Display>(item: T) {
    item.summarize();
}

pub fn notify<T>(item: T) -> i32
    where T: Summary{}

fn largest<T: PartialOrd + Copy>(list: &[T]) -> T {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

```

* lifetime

```
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
let s: &'static str = "I have a static lifetime.";
```

## 11 自动测试

cargo test [--help] [--test-threads=1] [--nocapture]

```
#[cfg(test)]
mod tests {
    #[test]
    #[should_panic]
    fn other() {
        assert_eq!(2 + 2,4);
        assert_ne!();
        assert!(false);
        panic!();
    }
}
```

## 12 I/O

ripgrep

- 先写test工程
- 再写实现
- 最后写外部逻辑
- 使用标准stderr错误

## 13 函数特性

```
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

## 15 智能指针

### Box<T>堆上分配值

Box<T>是指针，所以一直知道Box<T>空间大小

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}
let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
```

Deref,类似模板函数实现`*(y.deref()) == *y``*`后面跟引用(即指针)，deref返回一个引用没有出让所有权，

```rust
impt<T> Deref for MyBox<T> { //堆上的空间
    type Target = T;
    fn deref(&self) -> &T {
        &self.0
    }

    fn new(x: T) -> MyBox<T> {MyBox(x)}
}
```

Drop,类似析构函数,超过作用域自动释放空间,不能手动调用，可用std::mem:drop()函数取消自动调用

```rust
impt Drop for CustomerSmartPointer {
    fn drop(&mut self) {
        // Do something
    }
}
```

### Rc<T>允许多个ownership

单线程用,类似c++中的shared_ptr<>

std::rc::RC::{new, clone};

### Ref<T>，RefMut<T>通过RffCell<T>运行时借用borrow所有权

如Rc<T>一样是单线程用

- Rc<T>允许多个owner拥有同一个数据，Box<T>和RefCell<T>只有 有一个owner
- Box<T>允许可变或不可变借出，Rc<T>只允许不可变借出RefCell<T>和Box<T>一样，但是是在运行时，其他是在编译时
- 由于是RefCell<T>在运行时借出修改，所以可以是不修改的借出也能在运行时修改

## 17 OOP

## 18. Patterns and Matching

match x {
    Some(x) if x < 5 => pass,
    Some(1) | Some(2) => pass,
    Some(x) => pass,
    _ =>
}

Point{x: i32, y: i32, z: i32}

match p {
    Point(x, ..) => pass,
    Point(.., z) => pass,
    Point{x, y, z} | Point{0, 1, 2} => pass,
    Point{x: id @ 3..=10, y, z} => pass,
    Point{x: 3..=10, y, z} => pass,
}

## 19. Advanced feature

### unsafe

`unsafe`:Keep unsafe blocks small

为了隔离unsafe代码，最好封装到安安全的抽象并提供安全的API

引用、智能指针、内存指针区别：
- 都忽略借用(borrowing)规则(拥有两个可变和不变指针或指向同一地址的多个可变指针)
- 都不能确保指向有效地址
- 都允许为null空
- 都不能自动析构

```rust
unsafe fn unsafe_funtc() {}
unsafe trait foo {}
unsafe impt foo for i32 {}

fn main() {
    let a = 5;
    let i = &a as *const i32;
    let j = &mut a as * i32;
    unsafe {
        prinln!("i: {}, j: {}", i, j);
    }
}

```

*FFI*

```rust
extern "C" {
    fn abs(input: i32) -> i32;
}

fn main() {
    unsafe {
        println!("....: {}", abs(-3));
    }
}

// no_mangle让生成的ABI调用名称不变
#[no_mangle]
pub extern "C" fn call_from_c {
    println!("Just called a Rust function from C!");
}
```

### Advanced trait

```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<self::Item>;
}

impl Iterator for Counter {
    type Item = i32;
    fn next(&mut self) -> Option<self::Item> {}
}

```
`std::ops`有trait列表清单

```rust
trait human {
    fn name(&self) -> String;
}

impl human for A {
    fn name(&self) -> String;
}

impl human for B {
    fn name(&self) -> String;
}

trait animal {
    fn name() -> String;
}

impl dog {
    fn name() -> String;
}

impl animal for dog {
    fn name() -> String;
}

fn main() {
    let person = human;
    A::name(&person);
    B::name(&person);
    person.name();

    let d = dog;
    d.name();
    <dog as animal>::name(); //<Type as trait>::function(...);
}

```

### Advanced Types

```rust
type Thunk = Box<dyn fn() + Send + 'static>;
let f: Thunk = Box::new(|| println!("hi"));

fn takes_long_type(f: Thunk) {}
fn return_long_type() -> Thunk {}

fn generic<T: ?Sized> (t: &T) {}
```
never type: ! `fn bar(&self) -> ! { match self { Num(_)=> self, Err(_)=> continue } }`


### Advanced Functions and Slosures

函数指针

```rust
fn return_closure() -> Box<dyn fn(i32)->i32> {
    Box::new(|x| x + 1)
}
```

### Macros

```rust
#[macro_export]
macro_rules! vec {
    ($($x: expr), *) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
             )*
             temp_vec
        }
    }
}

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
}
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
}

#[derive(HelloMacro)]
struct Pancakes;
```

### Practise

