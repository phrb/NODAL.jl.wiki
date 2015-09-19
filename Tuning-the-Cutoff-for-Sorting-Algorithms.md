### Tuning the cutoff for Sorting Algorithms
***
This example is a little more complex. We will use a recursive implementation of the QuickSort algorithm, and an iterative implementation of the InsertionSort algorithm. Our configuration will have a single parameter, that controls at which input size QuickSort pass the job to InsertionSort. First, let's define the cost function:
```jl
@everywhere function sorting_cutoff(config::Configuration, args::Dict{ASCIIString, Any})
    A      = copy(args["array"])
    cutoff = config.value["cutoff"]
    @elapsed quicksort!(A, cutoff)
end
```
This function will be defined in every julia worker available, and it copies an array previously generated and sorts it with a cutoff value provided by a configuration. It then returns the time elapsed during sorting as the cost for this configuration. This allows the search techniques to search the space defined by our configuration.

Now, let's set up our tuning run. This involves generating the array to be sorted and a dictionary for the parameters of our function:
```jl
array_size   = 100_000
cutoff       = 15
iterations   = 2_000
report_after = 1_0

args  = Dict{ASCIIString, Any}()
args["array"] = rand(array_size)

@elapsed quicksort!(rand(10), 5)
```
Note that we run quicksort for a short input and cutoff, to make sure the REPL has compiled everything we'll need during the optimization process.

Finally, we define the configuration, wrap the optimization method inside a task, and start the run:
```jl
configuration = Configuration([NumberParameter(0, array_size, cutoff, "cutoff")],
                               "Sorting Cutoff")

result = @task optimize(sorting_cutoff,
                        configuration,
                        args         = args,
                        iterations   = iterations,
                        report_after = report_after,
                        evaluations  = 6,
                        instances    = [4])
partial = None
for i = 0:iterations
    partial = consume(result)
end
```
Running the code, we get:
```jl
% julia -p 2 examples/sorting.jl
---
(other partial results)
---
[Partial Result] [Cost] 0.011318 
[Technique] Simulated Annealing [Found in Iteration]  1723 
[Current Iteration]  1990

[Final Result]        :
[Technique]           : Simulated Annealing
[Cost]                : 0.011318
[Found in Iteration]  : 1723
[Function Calls]      : 10338
[Start Configuration]
  [Configuration] Configuration{NumberParameter{Int64}}
  (name: Sorting Cutoff,
    [Parameters]
     ==========
    ("cutoff",
    [NumberParameter] NumberParameter{Int64}
    (name: cutoff, min: 0.000000, max: 100000.000000, value: 15.000000)
)
     =========
  )
[Minimum Configuration]
  [Configuration] Configuration{NumberParameter{Int64}}
  (name: Sorting Cutoff,
    [Parameters]
     ==========
    ("cutoff",
    [NumberParameter] NumberParameter{Int64}
    (name: cutoff, min: 0.000000, max: 100000.000000, value: 89.000000)
)
     =========
  )
```
Note that we can run julia with an arbitrary number of processes. You can also experiment with the ```evaluations``` and ```instances``` parameters, that control the number of calls to the cost function before we calculate a result (it will be the median of ```evaluations``` runs), and the number of concurrent instances of search techniques that will be run (```instances```).