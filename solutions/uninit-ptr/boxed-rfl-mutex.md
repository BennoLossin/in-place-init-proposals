```rust
// First, bindings from the C-side
mod bindings {
    pub type mutex;

    pub unsafe fn __mutex_init(ptr: *mut mutex);
}
#[repr(transparent)]
pub struct Opaque<T> {
    value: UnsafeCell<MaybeUninit<T>>,
    _pin: PhantomPinned, // should be replaced with `UnsafePinned`
}

impl<T> Opaque<T> {
    pub fn ffi_init<'a>(&'a uninit self, init_func: FnOnce(*mut T))
        -> &'a own<'a> Self
    {
        init_func(self as *mut self);
        assume_init(self)
    }
    
    pub fn try_ffi_init<'a, E>(
        &'a uninit self,
        init_func: FnOnce(*mut T) -> Result<(), E>
    ) -> Result<&'a own<'a> Self, E> {
        init_func(self as *mut self)?;
        Ok(assume_init(self))
    }
}
// For illustration purpose, we conjure `PinInit` as analogy to
// the `PinInit` trait from `pin_init` crate,
// except this is not part of our proposal yet.
// We also add support for UnsafeCell with this new trait.
pub trait PinInit {
    type Target;
    type Error;
    fn try_init<'a>(self, dest: &'a uninit Self::Target)
        -> Result<&'a own<'a> Self::Target, Self::Error>;
}
impl<T> UnsafeCell<T> {
    pub fn pin_init<'a, PI: PinInit>(&'a uninit self, value: PI)
        -> Result<&'a own<'a> Self, PI::Error>
    {
        self.value <- value.try_init(&uninit self.value)?;
        Ok(self)
    }
}
/// The canonical kernel mutex
#[pin_data]
pub struct Mutex<T> {
    #[pin]
    mutex: Opaque<bindings::mutex>,
    #[pin]
    value: UnsafeCell<T>,
}
impl<T> Mutex<T> {
    pub fn new<'a, PI: PinInit<Target = T>>(&'a uninit self, value: PI)
        -> Result<&'a own<'a> Self, PI::Error>
    where
        E: From<Infallible>,
    {
        self.mutex <- Opaque::ffi_init(
            &uninit self.mutex,
            |ptr| unsafe {
                bindings::__mutex_init(ptr);
            }
        );
        self.value <- value.try_init(&uninit self.value)?;
        Ok(self)
    }
}
```