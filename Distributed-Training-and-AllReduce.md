Two accelerators train copies of a neural network on different examples. After backpropagation each holds a gradient for its local minibatch. Before applying the optimizer step, the accelerators need to agree on the numerical update. An **all-reduce** combines arrays from the participants using a specified operation and returns the combined array to each of them. For training, the operation is often elementwise summation. How the inputs were normalized determines what that sum means.

## Worked example — two batches of different sizes

Consider one parameter in the network. Both workers start with the value 4. The training objective gives every example equal weight. Suppose their gradient summaries are as follows.

| Worker | Examples | Sum of individual gradients | Local mean |
| --- | ---: | ---: | ---: |
| A | 2 | 12 | 6 |
| B | 6 | 12 | 2 |

An equal average of the two local means gives 4. The mean gradient over all eight examples is $(12+12)/(2+6)=3$. To get the latter result, the workers can sum the local gradient totals and sample counts, then divide 24 by 8. Equivalently they can weight the local means by 2/8 and 6/8. A plain gradient descent step with learning rate 0.25 moves both parameters to $4-0.25\times3=3.25$. Treating the local means equally would move them to 3. Both computations can synchronize perfectly while answering different statistical questions.

## How the gradients travel

In a ring all-reduce, workers can divide a gradient array into chunks. During reduce-scatter, chunks travel around the ring and accumulate partial sums until each worker has one complete chunk. During all-gather, the workers circulate those completed chunks so that everyone has the full result. The relative costs depend on message size, topology, and contention. Patarasuk and Yuan derive bandwidth results under specified communication assumptions. [Patarasuk and Yuan, 2009](https://doi.org/10.1016/j.jpdc.2008.09.002)

A deep network also offers scheduling choices. Gradients for some layers become available while backpropagation is still computing others. PyTorch's distributed data parallel design groups gradients into buckets so some communication can overlap that remaining computation. To interpret a benchmark, record the model, batch sizes, hardware, and whether it measures the collective alone or a complete optimizer step. [Li and colleagues, 2020](https://arxiv.org/abs/2006.15704)

A collective assumes a particular group participates in a matching operation. It provides neither an ordered history of training steps nor a durable checkpoint. Restarting a failed job requires decisions about membership, which saved state to load, and whether the examples in an interrupted step will be processed again. Identical optimizer updates also require consistent parameter and optimizer state on the participating workers.

## Exercise

Worker B’s six examples are split evenly across three workers, each with mean gradient 2. A still has two examples and mean 6. What does an equal average of the four workers’ means give now? Why did it change?

**Answer.** The average is $(6+2+2+2)/4=3$. All four workers now represent two examples each, so equal worker weights coincide with equal example weights. The underlying eight-example objective and its gradient stayed the same.

Related reading · [Consensus fundamentals](https://github.com/onConsensus/website/wiki/Consensus-Fundamentals) · [Distributed snapshots and consistent cuts](https://github.com/onConsensus/website/wiki/Distributed-Snapshots-and-Consistent-Cuts) · [AI security research lab](https://github.com/onConsensus/website/wiki/AI-Security-Research-Lab)