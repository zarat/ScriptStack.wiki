Threading

```
var queue;

function enqueue()
{
    var value= 0;
    while(true)
    {
        queue += value;
        Print("Queued: " + value);
        ++value;
    }
}

function dequeue()
{
    while(true)
    {
        var index, value;
        foreach (index, value in queue)
        {
            queue -= value;
            Print("Dequeued: " + value);
            break;
        }
    }
}

function main()
{
    queue = {};
    run enqueue();
    run dequeue();
    while(true) 
        yield;
}
```

Concurrency
```
var QUEUE_LOCK;

var queue;

function enqueue()
{
    var value= 0;
    while(true)
    {
        lock QUEUE_LOCK
        {
            queue += value;
            Print("Queued: " + value);
            ++value;
        }
    }
}

// dequeueing process
function dequeue()
{
    while(true)
    {
        lock QUEUE_LOCK
        {
            var index, value;
            foreach (index, value in queue)
            {
                // remove first element from queue
                queue -= value;
                Print("Dequeued: " + value);
                break;
            }
        }
    }
}

function main()
{
    QUEUE_LOCK = "queue_lock";
    queue = {};
    run enqueue();
    run dequeue();
    while(true) yield;
}
```