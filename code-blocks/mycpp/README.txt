# _tmp/code-blocks/mycpp/README.txt: code blocks extracted from Markdown/HTML

# block 0
oil$ build/py.sh all

# block 1
oil$ bin/osh -c 'echo hi'  # running interpreted Python
hi

# block 2
# We need libssl-dev, libffi-dev, zlib1g-dev to bootstrap Python
oil$ build/deps.sh install-ubuntu-packages

# block 3
oil$ build/deps.sh fetch

# block 4
oil$ build/deps.sh install-wedges

# block 5
oil$ ./NINJA-config.sh
oil$ ninja              # translate and compile, may take 30 seconds

oil$ _bin/cxx-asan/osh -c 'echo hi'  # running compiled C++ !
hi

# block 6
oil$ mycpp/TEST.sh test-translator
... 200+ tasks run ...

# block 7
class Foo;
class Bar;

- Collect classes and their method names
- Collect classes and their namespace names

# block 8
class Foo {
  void method();
};
class Bar {
  void method();
};

# block 9
myint = 99
with switch(myint) as case:
    if case(42, 43):
        print('forties')
    else:
        print('other')

# block 10
val = value.Str('foo)  # type: value_t
with tagswitch(val) as case:
    if case(value_e.Str, value_e.Int):
        print('string or int')
    else:
        print('other')

# block 11
s = 'foo'
with str_switch(s) as case:
    if case("foo")
        print('FOO')
    else:
        print('other')

# block 12
val = value.Str('foo)  # type: value_t

with tagswitch(obj) as case:
    if case(value_e.Str):
        val = cast(value.Str, val)  # BAD: conflicts with first declaration
        print('s = %s' % val.s)

    elif case(value_e.Int):
        val = cast(value.Int, val)  # BAD: conflicts with both
        print('i = %d' % val.i)

    else:
        print('other')

# block 13
val = value.Str('foo')  # type: value_t

UP_val = val  # temporary variable that will be casted

with tagswitch(val) as case:
    if case(value_e.Str):
        val = cast(value.Str, UP_val)  # this works
        print('s = %s' % val.s)

    elif case(value_e.Int):
        val = cast(value.Int, UP_val)  # also works
        print('i = %d' % val.i)

    else:
        print('other')

# block 14
value_t* val = Alloc<value::Str>(str42);
value_t* UP_val = val;

switch (val->tag()) {
    case value_e::Str: {
        // DIFFERENT local var
        value::Str* val = static_cast<value::Str>(UP_val);
        print(StrFormat(str43, val->s))
    }
        break;
    case value_e::Int: {
        // ANOTHER DIFFERENT local var
        value::Int* val = static_cast<value::Int>(UP_val);
        print(StrFormat(str44, val->i))
    }
        break;
    default:
        print(str45);
}

# block 15
    case value_e::Str: {
        val = static_cast<value::Str>(val);  // BAD: val reused
        print(StrFormat(str43, val->s))
    }

# block 16
with ctx_Foo(42):
  f()

# block 17
{
  ctx_Foo tmp(42);
  f()

  // destructor ~ctx_Foo implicitly called
}

# block 18
gStr = 'foo'   
gList = [1, 2]  # type: List[int]
gDict = {'bar': 42}  # type: Dict[str, int]

# block 19
if cond:
  sig = proc_sig.Open  # type: proc_sig_t
                       # bad because mycpp HOISTS this
else:
  sig = proc_sig.Closed.CreateNull()
  sig.words = words    # assignment fails
return sig

# block 20
sig = None  # type: proc_sig_t
if cond:
  sig = proc_sig.Open  # type: proc_sig_t
                       # bad because mycpp HOISTS this
else:
  closed = proc_sig.Closed.CreateNull()
  closed.words = words    # assignment fails
  sig = closed
return sig

# block 21
if cond():
    a = ''

if n < 0:
    # UnboundLocalError: local variable 'a' referenced before assignment
    raise error.FailGlob('Pattern %r matched no files' % a,
                         loc.Missing)

# block 22
StackRoots _r({&var1, &var2});

