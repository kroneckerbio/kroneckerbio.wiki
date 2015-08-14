### Optional arguments
Optional arguments should generally follow the following template:

```
function con = experimentInitialValue(m, s, inp, dos, name)

if nargin < 5
    name = [];
    if nargin < 4
        dos = [];
        if nargin < 3
            inp = [];
            if nargin < 2
                s = [];
            end
        end
    end
end

if isempty(s)
    s = m.s;
end
if isempty(inp)
    inp = inputConstant(m, m.u);
end
if isempty(dos)
    dos = doseZero(m);
end
if isempty(name)
    name = '';
end
```

The missing parameters are first assigned an empty matrix using nested `if` statements. The test should be if `nargin` is less than the index of the parameter. The temporary default value should be the empty matrix, so that the empty matrix can be used by the user to indicate an argument that they want to take the default value. Then all empty parameter values are converted to the appropriate default values.

In rare cases, a parameter with an empty value may have meaning different from leaving that parameter off entirely. In such cases, the final default value should be assigned within the nested `if` block.