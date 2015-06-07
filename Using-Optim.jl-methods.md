#### Using Optim.jl methods
***
Let's use the Simulated Annealing algorithm implemented in Optim.jl to optimize the Rosenbrock function. We will represent the problem as a ```Configuration``` with two ```NumberParameter```, which are ```Float64``` values constrained to an interval.
```jl
using StochasticSearch

configuration = Configuration([NumberParameter(-2.0, 2.0, 0.0,"a"),
                               NumberParameter(-2.0, 2.0, 0.0,"b")],
                               "rosenbrock_config")
```
Here, the interval is ```[-2.0, 2.0]```, and both parameters start at point ```0.0```. In this example we will use the default neighboring and perturbation methods already implemented in StochasticSearch, so the next step is defining the Rosenbrock function. The ```Symbol``` ```:rosenbrock_config``` is simply an identifier for this configuration.
```jl
function rosenbrock(x::Array)
    return (1.0 - x[1])^2 + 100.0 * (x[2] - x[1]^2)^2
end
```
StochasticSearch converts configurations into ```Array{Number}```, and does not keep the intervals they are constrained to inside the array. Therefore, the boundaries set by the parameters are not respected when optimizing a configuration in this way.

The optimization is done with:
```jl
result = optimize!(rosenbrock, configuration, iterations = 100_000)
```
Now, ```result``` contains an object that describes the results of the optimization. Running the code on the REPL, and adding a ```println(result)```, we have:
```jl
$ julia examples/optim_rosenbrock.jl
[Final Result]        :
[Technique]           : Simulated Annealing
[Cost]                : 0.000117
[Found in Iteration]  : 100000
[Function Calls]      : 100001
[Start Configuration]
  [Configuration] Configuration{NumberParameter{Float64}}
  (name: rosenbrock_config,
    [Parameters]
     ==========
    ("b",
    [NumberParameter] NumberParameter{Float64}
    (name: b, min: -2.000000, max: 2.000000, value: 0.000000)
)
    ("a",
    [NumberParameter] NumberParameter{Float64}
    (name: a, min: -2.000000, max: 2.000000, value: 0.000000)
)
     =========
  )
[Minimum Configuration]
  [Configuration] Configuration{NumberParameter{Float64}}
  (name: rosenbrock_config,
    [Parameters]
     ==========
    ("b",
    [NumberParameter] NumberParameter{Float64}
    (name: b, min: -2.000000, max: 2.000000, value: 1.001070)
)
    ("a",
    [NumberParameter] NumberParameter{Float64}
    (name: a, min: -2.000000, max: 2.000000, value: 1.003218)
)
     =========
  )
```
The original ```Configuration``` object is already updated with the optimized results. Since we're using the Optim.jl interface for the optimization, we'll have to convert the configuration to an ```Array``` so we can check the results with the ```rosenbrock``` function. This can be done with:
```jl
 a = ASCIIString[]
 println(rosenbrock(convert(Array{Number}, configuration, a)))
```
This would print the value ```0.00011708753625174494```, for this example.

At this moment, StochasticSearch.jl does not offer support for parallel evaluation of cost functions or multiple concurrent search instances with Optim.jl methods.
