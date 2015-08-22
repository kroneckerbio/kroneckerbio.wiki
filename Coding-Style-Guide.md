### Function names
Top-level function names are those that form of the core of the KroneckerBio API. They are written in CamelCase (e.g. `LoadModelMassActionAmount`, `AddCompartment`, `FinalizeModel`). Many of the top-level function are generic. Only the generic functions are CamelCase; the specific implementations are in camelCase (see below). These functions always reside in the `Source` directory.

All functions that have utility outside of modeling are in lowercase, matching the naming conventions of Matlab when appropriate (e.g. `vec`, `normbndrnd`, `entropy`). This naming convention is intended to smooth over the holes that are plugged in the generic Matlab API by KroneckerBio. These functions are usually used internally by Kronecker, but sometimes they are just generally useful for Matlab programming. These function reside in either the `Source` directory or one of the compatibility directories.

Local functions (those at the bottom of a file) are in snake_case (e.g. `clean_names`, `vectorize_u`, `objective`).

All other functions are in camelCase. These functions are all functions whose only use is in KroneckerBio modeling, but whose importance is less than those of the top-level functions. If these functions are not intended for direct user calling, they reside in the `Source/private` directory and the in the `Source` directory otherwise.

### Variable names
Variable names should follow snake case (e.g. `default_opts`, `n_con`, `i_obj`). Mathematical variables may retain their mathematical formatting (e.g. `k`, `dfdx`, `D`).

### Loop variables
Loop indexes should should start with `i_` and end with the name of the array they are looping, unless the array has a mathematical name, in which case omit the underscore (e.g. `i_obj`, `i_con`, `ik`).

The length of the array should start with `n_` and end with the name of the array, unless the array has a mathematical name, in which case omit the underscore (e.g. `n_con`, `nx`, `nTq`).

There are often variables that are local to the body of a loop either because it is an element of the array being looped over or a temporary value being computed. (A variable is local if it is used locally even if Matlab's scoping rules allow it to be visible outside the loop.) Such variables may be named as the name of the array with `_i` appended (e.g. `con_i`, `x_i`, `dx0dT_i`). There are many cases where a better name is warranted, so this is a weak guidance.

```
discrete_times_all = cell(n_obj,1);
for i_obj = 1:n_obj
    [G_disc_i, temp] = obj(i_obj,i_con).G(ints(i_obj));
    discrete_times_all{i_obj} = row(unique(temp));
    G_disc = G_disc + opts.ObjWeights(i_obj,i_con) * G_disc_i;

    Dk_i = obj(i_obj,i_con).dGdk(ints(i_obj));
    Ds_i = obj(i_obj,i_con).dGds(ints(i_obj));
    Dq_i = obj(i_obj,i_con).dGdq(ints(i_obj));
    Dh_i = obj(i_obj,i_con).dGdh(ints(i_obj));
    D_disc_i = [Dk_i(opts.UseParams); Ds_i(UseSeeds_i); Dq_i(UseInputControls_i); Dh_i(UseDoseControls_i)];

    n_disc = numel(discrete_times_all{i_obj});
    for i_disc = 1:n_disc
        t_i = discrete_times_all{i_obj}(i_disc);
        dydT_i = reshape(ints(i_obj).dydT(t_i), ny, inT);
        dGdy_i = row(obj(i_obj,i_con).dGdy(t_i, ints(i_obj)));

        % D = sum(dGdy(t) *{y.y} dydT(t), t) + dGdT
        D_disc_i = D_disc_i + vec(dGdy_i * dydT_i); % _y * y_T -> _T -> T_
    end

    D_disc = D_disc + opts.ObjWeights(i_obj,i_con) * D_disc_i;
end
```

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

### Optional commas
In Matlab, commas are optional in `[a, b]`. The commas should be present except when concatenating strings, in which case they should be absent.

### Unused outputs
Unused return values from function should be suppressed with a tilde:

```
[~, inds] = sort(A);
```

[This syntax has been present since Matlab 2009b.](http://blogs.mathworks.com/loren/2009/09/11/matlab-release-2009b-best-new-feature-or/).

### Final newlines
All source files should end with a newline.

### Length
Never under any circumstances use the Matlab function `length`. It is severely broken. Use `numel` instead.