_Please forgive me for not listing all the fields._

```rust
let output;
output <- raw::HwDataA::ver {
    unk_d20 <- f32!(65536.0), 
    unk_e10_0 <- {
        let filter_a = f32!(1.0) / pwr.se_filter_time_constant.into();
        raw::HwDataA130Extra {
            unk_58: 0x1,
            gpu_se_filter_a_neg: f32!(1.0) - filter_a,
            // ...
        }
    },
    // T. Cramer: it would be cool to be able to promise to LLVM
    // that particular memory has already been zeroed (e.g. via
    // a zero page mapped into virtual memory or via calloc).
    ..Zeroable::zeroable()
};
```