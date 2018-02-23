# Task Parallel Library

## Start a task
In this case the task will result in a int.
The signature of the lambda action is `Func<object, int>` 
Where the object parameter is an intialisation object for the Task

	var task = Task<int>.Factory.StartNew(action, obj);
	
## Wait on completion
A task can be waited on with `task.Wait(timeout);`

## Task Array
All the tasks in an array can be waited on with `Task.WaitAll(taskArray, timeOut);`

Note that if the taks throws an exception, this line will throw an AggregateException 
with one exception per task that threw an exception.

`Task.WaitAny(taskArray, timeOut);` will select the first to return.

## Cancellation Token
The wait for a task can be passed a cancellation token. E.g. captured at delegate creation.
If the token source is cancelled the token.IsCancelRequested is set to true;
### NOTE the token source is IDisposable (!)

	var tokenSource = new CancellationTokenSource();
	var token = tokenSource.Token;
	
	Task.Factory.StartNew( iteration => DoSomeWork((int)iteration, token), i, token);
	
	tokenSource.Cancel();
	
in DoSomeWork=>
	static void DoSomeWork(int taskNum, CancellationToken ct)
	{
		// Was cancellation already requested? 
		if (ct.IsCancellationRequested == true)
			//exit 
		//or the following will do the check and throw an OperationCanceledException 
		ct.ThrowIfCancellationRequested();
			
		//and check again in each work cycle.
	}

if the parent did a `Task.WaitAll()` The inner exception of each exception in the aggrigate exception
would be a TaskCancelledExcption

If you need to turn a Wait Handle into a Task use this helper

	using System;
	using System.Threading;
	using System.Threading.Tasks;
	
	/// <summary>
	/// Extension to allow wait handle be used as a Task
	/// </summary>
	public static class TaskHelpers
	{
		/// <summary>
		/// extension method to turn a wait handle into a task
		/// </summary>
		/// <param name="waitHandle">wait handle to turn into a task for Wait</param>
		/// <returns>The task created from the <cref>WaitHandle</cref></returns>
		public static Task WaitOneAsync(this WaitHandle waitHandle)
		{
			if (waitHandle == null)
			{
				throw new ArgumentNullException("waitHandle");
			}
	
			var tcs = new TaskCompletionSource<bool>();
			var rwh = ThreadPool.RegisterWaitForSingleObject(
				waitHandle,
				delegate { tcs.TrySetResult(true); }, 
				null, 
				-1, 
				true);
	
			var t = tcs.Task;
	
			t.ContinueWith(_ => rwh.Unregister(null));
	
			return t;
		}
	}

## if you need to await a range of tasks
use 

	Task.WaitAll(tasklist);


## if you need to join tasks

	someTask.ContinueWith( t => /* t is a task in the final state */)

	Task.WhenAll(taskList).ContinueWith( at => { /* at is an array of tasks in their final state*/}) //await or whatever...


there are two main variants of Continue with

	Task.ContinueWith(Action<Task>)
	Task.ContinueWith<TResult>(Func<Task, TResult>)

note that if  `TResult` is of type `Task` - another continue can be chained.

Note that in the body of the `ContinueWith` gets a plain `Task` as a parameter, so the result value (if any) must be cast in some way.

##If you need a traditional Wait object
example - wait ona timeout
	bool completed = token.WaitHandle.WaitOne(TimeSpan.FromSeconds(60));