## What is Rust?

Rust is a system programing language that runs blazingly fast, prevents segfaults, and guarantees thread safety[1]. Rust is sponsored by the Mozilla Foundation, and originally is a personal project of Mozilla employee Graydon Hoare back in 2006.

Rust is the most loved language by developers with 73% according to the stack overflow statics [figure 1].
![](https://storage.googleapis.com/cdn.thenewstack.io/media/2016/05/Rust-Popularity.jpg)

So what is the design goal of rust? The target of rust is to guarantee the developer the "safe code". The language manages this objects while developer does not need to concern about pointers and memory allocation problems.


## Compare with other languages
As Alex Crithon presents in his talk[2]: we have so many languages already, for them we have this kind of spectrum of safety versus control. For examples, C/C++ gives more control but less safety. Developers have to be very careful to manage their code to write correct and bug-free code. While Python trade off control for more safety. And java is kind of in the middle between for these two properties. Rust can default the developer's unsafe code to safe code.

## Rust how to
For Linux/MacOS users, to install, run following in command line:

$ curl -sf -L https://static.rust-lang.org/rustup.sh | sh

For windows, you can download [here](https://static.rust-lang.org/dist/rust-1.0.0-beta-x86_64-pc-windows-gnu.msi).

After install, you can check the version with:

$ rustc — version

rustc 1.20.0

Now let start with a "Hello World" function:

```
fn main()
{
   println!("Hello World!");
}
```

println! is called as a macro. To compile, use "rustc" to get a "hello" binary:

$ rustc hello.rs

to execute:

$ ./hello
Hello World!

The syntax of Rust is similar to C/C++, control flow keywords include: if, else, while, for. And following are the basic data Types: Boolean, Characters, Numerical (integers, floats), arrays, Tuples, Strings. However, there are certain differences, you can refer to [4] for details.

## Key concept of Rust:
### Ownership
compare the C++ code and Rust code:

```
int *dangling(void)
{
    int i = 1234;
    return &i;
}

int add_one(void)
{
    int *num = dangling();
    return *num + 1;
}

```
The above C++ have a problem: dangling returns a reference, and num in add_one() will points to some garbage values. Another similar thing in C++ code is that your code may attempt to access something that is deallocated.

```
fn dangling() -> &int {
    let i = 1234;
    return &i;
}

fn add_one() -> int {
    let num = dangling();
    return *num + 1;
}
```
On the contrast, rust will not allow such things happen. If you compile above rust code, you will get error message
```
temp.rs:3:11: 3:13 error: borrowed value does not live long enough
temp.rs:3     return &i;

temp.rs:1:22: 4:1 note: borrowed pointer must be valid for the anonymous lifetime #1 defined on the block at 1:22...
temp.rs:1 fn dangling() -> &int {
temp.rs:2     let i = 1234;
temp.rs:3     return &i;
temp.rs:4 }

temp.rs:1:22: 4:1 note: ...but borrowed value is only valid for the block at 1:22
temp.rs:1 fn dangling() -> &int {      
temp.rs:2     let i = 1234;            
temp.rs:3     return &i;               
temp.rs:4  }                            
error: aborting due to previous error
```
Because in rust, a pointer is "owned" by some code, and you can "borrows" it for certain time called "lifetime".
Rust checks whether the variable is valid or not. So when rusk knows the "i" will invalid after "danling" got returns, and gives the error: `error: borrowed value does not live long enough`.


## reference:
1. https://www.rust-lang.org/en-US/
2. https://www.youtube.com/watch?v=agzf6ftEsLU
3. https://towardsdatascience.com/rust-off-the-grid-introduction-to-rust-programming-language-58df4f2a5664
4. https://rustbyexample.com/
