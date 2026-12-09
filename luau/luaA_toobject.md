# luaA_toobject 

string `invalid argument #%d to '%s' (%s expected, got %s)` first xref

```c
void __fastcall __noreturn sub_2452BC0(__int64 a1, unsigned int a2, const char *a3)
{
  const char *v6; // rdi
  void *v7; // rax
  const char *v8; // rax

  v6 = (const char *)sub_2452AC0();
  v7 = sub_2444450(a1, a2);
  if ( v7 != nullptr )
  {
    v8 = (const char *)sub_24E0570(a1, a2: v7);
    if ( v6 != nullptr )
      sub_2453B30(a1, a2: "invalid argument #%d to '%s' (%s expected, got %s)", a2, v6, a3, v8);
    sub_2453B30(a1, a2: "invalid argument #%d (%s expected, got %s)", a2, a3, v8);
  }
  if ( v6 != nullptr )
    sub_2453B30(a1, a2: "missing argument #%d to '%s' (%s expected)", a2, v6, a3);
  sub_2453B30(a1, a2: "missing argument #%d (%s expected)", a2, a3);
}
```

second v_ with 2 args will be luaA_toobject

so offset is 0x2444450
