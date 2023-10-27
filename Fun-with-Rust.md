## how to use raw pointers
```rust

#[derive(Debug)]
struct A {
    a_value: i32
}

#[derive(Debug)]
struct B {
    a_ptr: *mut A
}

fn main() {
    let mut a: A = A { a_value: 5 };
    display(&setup(&mut a));
}

fn setup(a: &mut A) -> B {
    println!("setup:");
    println!("a is {:?}", a);

    let a_ptr: *mut A = a;
    println!("a_ptr is {:?}", a_ptr);

    let mut b: B = B {
        a_ptr: std::ptr::null_mut(),
    };
    println!("b is {:?}", b);

    b.a_ptr = a_ptr;
    
    println!("b is {:?}", b);

    b
}

fn display(b: &B) {
    println!("\ndisplay:");
    println!("b is {:?}", b);

    let a: &mut A = unsafe { &mut*b.a_ptr as &mut A };
    println!("a is {:?}", a);
    println!("a value is {}", a.a_value);
}
```