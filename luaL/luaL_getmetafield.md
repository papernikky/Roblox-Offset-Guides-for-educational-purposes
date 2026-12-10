# luaL_getmetafield

search for the string `cannot change a protected metatable`, go to the first xref, decompile ( press f5 if using ida ):

```c
  if ( (unsigned int)sub_2701A50((__int64)a1, a2: 1, a3: (__int64)&qword_6E26E40, a4) != 0 ) // <-- sub_2701A50 is the offset
    sub_26FFE40(a1, a2: "cannot change a protected metatable"); // <-- you're here
```

so the offset is sub_2701A50

<details>

<summary><b>verify</b></summary>

called with 3 arguments, if the returned thing is incorrect,  it errors with `cannot change a protected metatable`.
  
</details>
