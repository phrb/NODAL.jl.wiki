## Tunning Sorting Algorithms Cutoff
***
This example is a little more complex. We will use a recursive implementation of the QuickSort algorithm, and an iterative implementation of the InsertionSort algorithm. Our configuration will have a single parameter, that controls at which input size QuickSort pass the job to InsertionSort. First, let's define the cost function:
```jl
@everywhere function sorting_cutoff(config::Configuration, args::Dict{ASCIIString, Any})
    A      = copy(args["array"])
    cutoff = config.value["cutoff"]
    @elapsed quicksort!(A, cutoff)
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
```
