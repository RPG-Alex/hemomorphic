+++
title = "Why are you making me use traits?"
date = 2026-12-03

[taxonomies]
tags = ["rust", "traits", "generics", "type-system", "software-design"]
+++

# Why are you making me use traits? 

I have thoughts on the use of traits. Mostly I put off using them for as long as I could when I was learning to use Rust. And sometimes I still wonder exactly why I am using them.
<!-- more -->

## Why are you explaining traits?

What exactly is a trait? Lets look at the chapter from the [Rust book](https://doc.rust-lang.org/book/ch10-02-traits.html):

> A _trait_ defines the functionality a particular type has and can share with other types. We can use traits to define shared behavior in an abstract way. We can use _trait bounds_ to specify that a generic type can be any type that has certain behavior.

What? Whats a type? Like a data type? why would I want to do this? Why do people use this thing?  Maybe the [Rust by Example](https://doc.rust-lang.org/rust-by-example/trait.html) explanation will help clear things up:

> A `trait` is a collection of methods defined for an unknown type: `Self`. They can access other methods declared in the same trait.

Well, its a collection of methods, is that like a [series of tubes](https://en.wikipedia.org/wiki/Series_of_tubes)? Maybe we can riff on the example they give and define a trait. then we can apply that trait. Then we'll have a trait that we used. But *Why are you making me use traits?*
## What actually is the point of using a trait?

Well it looks like [MIT](https://web.mit.edu/rust-lang_v1.25/arch/amd64_ubuntu1404/share/doc/rust/html/book/first-edition/traits.html) has some more stuff we can read and feel smart about: 

> A trait is a language feature that tells the Rust compiler about functionality a type must provide.

Ok so now I feel like this is a bit less abstract and a bit more usage oriented. We would make a trait because we have more than 1  `type` we are working with and they all need to be able to offer the same functionality. 

Maybe we can look at how traits are used in the Rust std? 

### Numbers should all do number stuff

Lets look at a simple example, numbers. Rust has lots of number `types`, right? `i32`, `u32`, `f32`, and more! And I'm pretty sure I can do a lot of the same stuff with numbers of different types. So lets look at [`i32`](https://doc.rust-lang.org/std/primitive.i32.html#impl-Add-for-i32):

> `impl Add for i32`

I knew it! if you want to do addition you do it with the `Add` trait. What does that [trait](https://doc.rust-lang.org/std/ops/trait.Add.html) actually look like? 

```rust
pub trait Add<Rhs = Self> {
    type Output;

    // Required method
    fn add(self, rhs: Rhs) -> Self::Output;
}
```

Wow that's a boring `trait`, I think? It has 1 `type`, and one `method`. Why is this a trait? Why wouldn't you have a `trait` just called like `Arithmetic`? 

Like so:

```rust
pub trait Arithmetic<Rhs = Self> {
    type Output;

    // Required method
    fn add(self, rhs: Rhs) -> Self::Output;
    fn subtract(self, rhs: Rhs) -> Self::Output;
    fn divide(self, rhs: Rhs) -> Self::Output;
    fn multiply(self, rhs: Rhs) -> Self::Output;
}
```

Nice and clean! Also, what is `Rhs`? It *looks* like `Rhs` defaults to `Self` which is whichever `type` that is implementing `Add` `trait` from the `std` . So what does that even mean? 

The clue is how its used as a parameter in the `trait` methods: `...(self, rhs: Rhs)`. So it seems like whichever method we are implementing, it will take the `type`'s `self` as the first argument, and then the `Rhs`, which is also an implementation of the same `type` as the second argument? Why? Lets illustrate with `i32` + `i32`, since we know that it implements the `Add` trait:

```rust
use std::ops::Add;

fn main() {
    let num: i32 = 2;
    let other_num: i32 = 2;

    let sum = num.add(other_num);
    println!("{sum}");
}
```

which gives us:
`4` (surprise!)

Technically `Add` is usually used directly as `num + other_num`, but it can be invoked directly by importing it from the standard library.

But looking at how it is used, I think it might be clear what `Rhs` stands for? ~~Really hot syntax~~. Right hand side. thus the `self` parameter would be the left hand side:
`lhs + rhs = sum`

So we wind up with a rule that any `type` that implements the `Add` trait can add two values of its own type, unless you explicitly specify another type for `Rhs`. Why does that matter? 

### I'll tell you why this matters 

Given any `type` implementing the `Add` trait must now have an `add` method that has the same method signature, you can put guard rails on any new `types` you make that you want to be able to add two of that `type`:

```rust
use std::ops::Add;
#[derive(Debug)]
struct AnotherNumType {
	value: i32,
	another_value: i32,
}

impl Add for AnotherNumType {
    type Output = AnotherNumType; 
    
	fn add(self, rhs: AnotherNumType) -> AnotherNumType {
		AnotherNumType {
			value: self.value + rhs.value,
			another_value: self.another_value + rhs.another_value
		}
	}	
}

fn main() {
let first_num_type = AnotherNumType {
	value: 2,
	another_value: 3
};
let another_num_type = AnotherNumType {
	value: 2,
	another_value: 3
};
let sum = first_num_type + another_num_type;

println!("{:?}",sum);
}

```

and the output:

```bash
AnotherNumType { value: 4, another_value: 6 }
```

This example illustrates a few things:

1. I managed to trick myself into using a trait.
2. The `Add` trait can be applied to an arbitrary `type`
3. The actual behavior of the `Add` implementation is still up to the developer.

Notice I had to implement `Debug`  for the struct, that was just for convenience, to verify the output quickly.

What this means downstream from our `trait` implementation for `AnotherNumType` is that the `AnotherNumType` guarantees it implements the `Add` `trait`. Meaning anywhere you write something like this:

```rust
fn some_fn<T>(first: T, second: T, third: T) -> T
where
    T: Add<Output = T>,
{
    first + second + third
}
```

You can be sure that you'll be safe to use your `type`, in this case `AnotherNumType`. But Now we have new stuff. what is `T`?

## Don't make me talk about generics

We are getting into the weeds here, but a generic `type` is basically a type that could be anything. the `T` is an idiomatic default letter for a generic `type` that can be associated with a function parameter and/or return `type`. For this example, only the 
`where T: Add<Output = T>` part is relevant to what we are talking about (thankfully). The `Add` is here because it constrains which `types`, from being any possible `type`, to only types that implement the `Add` `trait`! Which means we can be confident that the `some_fn` will work on our `AnotherNumType`! Notice too that to complete the `Add` constraint the `Output` `type` also needs to be defined. In this case it will be the same as the input/parameter type: `T`, which is actually necessary for doing addition. If you try to do:

```rust
let num1: i32 = 1;
let num2: i64 = 1;
let sum = num1 + num2;
```

You will see:

```bash
error[E0277]: cannot add `i64` to `i32`
   --> src/main.rs:4:16
    |
  4 | let sum = num1 + num2;
    |                ^ no implementation for `i32 + i64`
    |
    = help: the trait `Add<i64>` is not implemented for `i32`
help: the following other types implement trait `Add<Rhs>`
```

Which makes sense, given `i32` hasn't implemented `Add<i64>`. Otherwise the `Add` `trait` implementations would get even more complicated and probably produce major problems (what happens if you try to add `i64::MAX` to an `i32`? How should the compiler handle that?).

### But what about `Arithmetic`?

Why doesn't Rust just have one `trait` to rule them all when it comes to math? 

The most obvious reason that stands out to me is that you might not *want* your `type` to do every type of arithmetic operation. If we look at what else implements the `Add` trait maybe we can get an idea, [when you see](https://doc.rust-lang.org/src/alloc/string.rs.html#2849):

```rust
impl Add<&str> for String
```

Oh right. We forgot about [concatenation](https://en.wikipedia.org/wiki/Concatenation)!

I suppose that would count as "adding" two strings together (it also gets used with the `+` operator!).

Another thing that comes to mind is the `trait` descriptions and then later implementations themselves, which means 1 method for `Add` vs the 4 methods that must be implemented in order to implement the `Arithmetic` trait I suggested.

Looking into this further, I came across the [Interface Segregation Principle (ISP)](https://www.40tude.fr/docs/06_programmation/rust/022_solid/solid_03.html) as well, which makes sense:

> No client should be forced to depend on methods it does not use.

Which seems like a good rule to follow when developing your own `trait`!

## So then, why are you making me use traits?

The central take away is that i was slow to adapt to using a `trait` for my own workflows, but they hold an inherent value in that they ensure functionality you want more than one `type` to be able to have are guaranteed to have that functionality. That guarantee is of course only about the existence of an implementation for whichever type, but with idiomatic naming and good documentation, extending a `trait` to different types is a powerful way to work with the Rust type-system. Combined with Generics (for another day!) you can do some pretty powerful stuff and be confident that your code will not only compile but that your `type` implementations do what you expect them to do, assuming you make the `type` methods for the `trait` actually do what they're supposed to do! 