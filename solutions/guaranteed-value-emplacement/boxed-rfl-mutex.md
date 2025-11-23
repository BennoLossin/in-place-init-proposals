```rust
mod bindings {
    pub type mutex;

    pub unsafe fn __mutex_init(ptr: *mut mutex);
}
```

```rust
#[pin_data]
pub struct Mutex<T> {
    // this is the C mutex exported by bindgen
    #[pin]
    mutex: Opaque<bindings::mutex>,
    #[pin]
    value: UnsafeCell<T>,
}

impl<T> Mutex<T> {
    pub fn new_with<Err>(value: impl PinInit<T, Err>) -> impl PinInit<Self, Err> {
        create_pin_init!{
            let pin data = unwrap_pin_init!(value);
            // Alternatively, we could use MaybeUninit
            let pin mut mutex = some_sentinel_value();
            unsafe { bindings::__mutex_init(&raw mut mutex) };
            Self { value, mutex }
        }
    }
}
```


```rust
pub type DriverData;

impl DriverData {
    fn new() -> impl PinInit<DriverData, Error>;
}
```

```rust
fn problem() -> Result<Pin<Box<Mutex<DriverData>>>, Error> {
    Box::pin_with(|| Mutex::new_with(DriverData::new()))
}
```
