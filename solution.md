A) 
i) true, num is a subtype of num
ii) False, bool is not a subtype of num
iii) False, mutable let fields are invariant 
iv) True, same as above but the mutable is a subtype of const
v) False, const is not a subtype of mutable
vi) False, incorrect field names
vii) false, missing source g 
viii) True, any <: Any
ix) False Any:< Bool is not possible

B)
i) Doesn't get stuck, returns 4. But this isn't well typed, as the arg for x is missing the g field 
ii) doesn't get stuck, since f can be passed through the subtype rule into the function. Returns 3. well typed with subtyping 
iii) doesn't get stuck, but returns true. This is because it is not well typed. Y is looking for just a num while x has a num and bool. when using fun with .g, the program just returns the object x passed in with .g, which is just true. Not well typed with subtyping.
iv) doesn't get stuck, and evalutes to 1. g = true, so z = x (1). Well typed with sub typing 