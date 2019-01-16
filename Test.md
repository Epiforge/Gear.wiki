<a name='assembly'></a>
# Gear.Components

## Contents

- [AsyncDisposable](#T-Gear-Components-AsyncDisposable 'Gear.Components.AsyncDisposable')
  - [IsDisposed](#P-Gear-Components-AsyncDisposable-IsDisposed 'Gear.Components.AsyncDisposable.IsDisposed')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-AsyncDisposable-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.AsyncDisposable.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-AsyncDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.AsyncDisposable.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-AsyncDisposable-Finalize 'Gear.Components.AsyncDisposable.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-AsyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.AsyncDisposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-AsyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.AsyncDisposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-AsyncDisposable-ThrowIfDisposed 'Gear.Components.AsyncDisposable.ThrowIfDisposed')
  - [UsingAsync(asyncDisposable,action,cancellationToken)](#M-Gear-Components-AsyncDisposable-UsingAsync-Gear-Components-IAsyncDisposable,System-Action,System-Threading-CancellationToken- 'Gear.Components.AsyncDisposable.UsingAsync(Gear.Components.IAsyncDisposable,System.Action,System.Threading.CancellationToken)')
  - [UsingAsync(asyncDisposable,asyncAction,cancellationToken)](#M-Gear-Components-AsyncDisposable-UsingAsync-Gear-Components-IAsyncDisposable,System-Func{System-Threading-Tasks-Task},System-Threading-CancellationToken- 'Gear.Components.AsyncDisposable.UsingAsync(Gear.Components.IAsyncDisposable,System.Func{System.Threading.Tasks.Task},System.Threading.CancellationToken)')
- [AsyncDisposableExtensions](#T-Gear-Components-AsyncDisposableExtensions 'Gear.Components.AsyncDisposableExtensions')
  - [UsingAsync(asyncDisposable,action,cancellationToken)](#M-Gear-Components-AsyncDisposableExtensions-UsingAsync-Gear-Components-IAsyncDisposable,System-Action,System-Threading-CancellationToken- 'Gear.Components.AsyncDisposableExtensions.UsingAsync(Gear.Components.IAsyncDisposable,System.Action,System.Threading.CancellationToken)')
  - [UsingAsync(asyncDisposable,asyncAction,cancellationToken)](#M-Gear-Components-AsyncDisposableExtensions-UsingAsync-Gear-Components-IAsyncDisposable,System-Func{System-Threading-Tasks-Task},System-Threading-CancellationToken- 'Gear.Components.AsyncDisposableExtensions.UsingAsync(Gear.Components.IAsyncDisposable,System.Func{System.Threading.Tasks.Task},System.Threading.CancellationToken)')
- [AsyncDisposablePropertyChangeNotifier](#T-Gear-Components-AsyncDisposablePropertyChangeNotifier 'Gear.Components.AsyncDisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-AsyncDisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.AsyncDisposablePropertyChangeNotifier.IsDisposed')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.AsyncDisposablePropertyChangeNotifier.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.AsyncDisposablePropertyChangeNotifier.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-Finalize 'Gear.Components.AsyncDisposablePropertyChangeNotifier.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.AsyncDisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.AsyncDisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-AsyncDisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.AsyncDisposablePropertyChangeNotifier.ThrowIfDisposed')
- [AsyncExtensions](#T-Gear-Components-AsyncExtensions 'Gear.Components.AsyncExtensions')
  - [AttemptSetResult\`\`1(taskCompletionSource,action)](#M-Gear-Components-AsyncExtensions-AttemptSetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Action- 'Gear.Components.AsyncExtensions.AttemptSetResult``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Action)')
  - [AttemptSetResult\`\`1(taskCompletionSource,func)](#M-Gear-Components-AsyncExtensions-AttemptSetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{``0}- 'Gear.Components.AsyncExtensions.AttemptSetResult``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{``0})')
  - [AttemptSetResultAsync\`\`1(taskCompletionSource,asyncAction)](#M-Gear-Components-AsyncExtensions-AttemptSetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task}- 'Gear.Components.AsyncExtensions.AttemptSetResultAsync``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{System.Threading.Tasks.Task})')
  - [AttemptSetResultAsync\`\`1(taskCompletionSource,asyncFunc)](#M-Gear-Components-AsyncExtensions-AttemptSetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task{``0}}- 'Gear.Components.AsyncExtensions.AttemptSetResultAsync``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{System.Threading.Tasks.Task{``0}})')
  - [AttemptTrySetResult\`\`1(taskCompletionSource,action)](#M-Gear-Components-AsyncExtensions-AttemptTrySetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Action- 'Gear.Components.AsyncExtensions.AttemptTrySetResult``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Action)')
  - [AttemptTrySetResult\`\`1(taskCompletionSource,func)](#M-Gear-Components-AsyncExtensions-AttemptTrySetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{``0}- 'Gear.Components.AsyncExtensions.AttemptTrySetResult``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{``0})')
  - [AttemptTrySetResultAsync\`\`1(taskCompletionSource,asyncAction)](#M-Gear-Components-AsyncExtensions-AttemptTrySetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task}- 'Gear.Components.AsyncExtensions.AttemptTrySetResultAsync``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{System.Threading.Tasks.Task})')
  - [AttemptTrySetResultAsync\`\`1(taskCompletionSource,asyncFunc)](#M-Gear-Components-AsyncExtensions-AttemptTrySetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task{``0}}- 'Gear.Components.AsyncExtensions.AttemptTrySetResultAsync``1(System.Threading.Tasks.TaskCompletionSource{``0},System.Func{System.Threading.Tasks.Task{``0}})')
- [AsyncSynchronizationContext](#T-Gear-Components-AsyncSynchronizationContext 'Gear.Components.AsyncSynchronizationContext')
  - [Post(d,state)](#M-Gear-Components-AsyncSynchronizationContext-Post-System-Threading-SendOrPostCallback,System-Object- 'Gear.Components.AsyncSynchronizationContext.Post(System.Threading.SendOrPostCallback,System.Object)')
  - [Send(d,state)](#M-Gear-Components-AsyncSynchronizationContext-Send-System-Threading-SendOrPostCallback,System-Object- 'Gear.Components.AsyncSynchronizationContext.Send(System.Threading.SendOrPostCallback,System.Object)')
- [ChangeNotificationExtensions](#T-Gear-Components-ChangeNotificationExtensions 'Gear.Components.ChangeNotificationExtensions')
  - [OnCollectionChanged(notifyingCollection,onCollectionChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnCollectionChanged-System-Collections-Specialized-INotifyCollectionChanged,System-Action{System-Collections-Specialized-NotifyCollectionChangedEventArgs}- 'Gear.Components.ChangeNotificationExtensions.OnCollectionChanged(System.Collections.Specialized.INotifyCollectionChanged,System.Action{System.Collections.Specialized.NotifyCollectionChangedEventArgs})')
  - [OnDictionaryChanged\`\`2(notifyingDictionary,onDictionaryChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnDictionaryChanged``2-Gear-Components-INotifyDictionaryChanged{``0,``1},System-Action{Gear-Components-NotifyDictionaryChangedEventArgs{``0,``1}}- 'Gear.Components.ChangeNotificationExtensions.OnDictionaryChanged``2(Gear.Components.INotifyDictionaryChanged{``0,``1},System.Action{Gear.Components.NotifyDictionaryChangedEventArgs{``0,``1}})')
  - [OnGenericCollectionChanged\`\`1(notifyingCollection,onGenericCollectionChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnGenericCollectionChanged``1-Gear-Components-INotifyGenericCollectionChanged{``0},System-Action{Gear-Components-INotifyGenericCollectionChangedEventArgs{``0}}- 'Gear.Components.ChangeNotificationExtensions.OnGenericCollectionChanged``1(Gear.Components.INotifyGenericCollectionChanged{``0},System.Action{Gear.Components.INotifyGenericCollectionChangedEventArgs{``0}})')
  - [OnPropertyChange\`\`2(obj,propertyName,onPropertyChanging,onPropertyChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChange``2-``0,System-String,System-Action{``1},System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChange``2(``0,System.String,System.Action{``1},System.Action{``1})')
  - [OnPropertyChange\`\`2(obj,propertyExpression,onPropertyChanging,onPropertyChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChange``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1},System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChange``2(``0,System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Action{``1},System.Action{``1})')
  - [OnPropertyChanged\`\`2(obj,propertyName,onPropertyChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanged``2-``0,System-String,System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChanged``2(``0,System.String,System.Action{``1})')
  - [OnPropertyChanged\`\`2(obj,propertyExpression,onPropertyChanged)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanged``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChanged``2(``0,System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Action{``1})')
  - [OnPropertyChanging\`\`2(obj,propertyName,onPropertyChanging)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanging``2-``0,System-String,System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChanging``2(``0,System.String,System.Action{``1})')
  - [OnPropertyChanging\`\`2(obj,propertyExpression,onPropertyChanging)](#M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanging``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1}- 'Gear.Components.ChangeNotificationExtensions.OnPropertyChanging``2(``0,System.Linq.Expressions.Expression{System.Func{``0,``1}},System.Action{``1})')
- [Disposable](#T-Gear-Components-Disposable 'Gear.Components.Disposable')
  - [IsDisposed](#P-Gear-Components-Disposable-IsDisposed 'Gear.Components.Disposable.IsDisposed')
  - [Dispose()](#M-Gear-Components-Disposable-Dispose 'Gear.Components.Disposable.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-Disposable-Dispose-System-Boolean- 'Gear.Components.Disposable.Dispose(System.Boolean)')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-Disposable-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.Disposable.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-Disposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.Disposable.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-Disposable-Finalize 'Gear.Components.Disposable.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-Disposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.Disposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-Disposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.Disposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-Disposable-ThrowIfDisposed 'Gear.Components.Disposable.ThrowIfDisposed')
- [DisposablePropertyChangeNotifier](#T-Gear-Components-DisposablePropertyChangeNotifier 'Gear.Components.DisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-DisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.DisposablePropertyChangeNotifier.IsDisposed')
  - [Dispose()](#M-Gear-Components-DisposablePropertyChangeNotifier-Dispose 'Gear.Components.DisposablePropertyChangeNotifier.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-DisposablePropertyChangeNotifier-Dispose-System-Boolean- 'Gear.Components.DisposablePropertyChangeNotifier.Dispose(System.Boolean)')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-DisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.DisposablePropertyChangeNotifier.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-DisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.DisposablePropertyChangeNotifier.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-DisposablePropertyChangeNotifier-Finalize 'Gear.Components.DisposablePropertyChangeNotifier.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-DisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.DisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-DisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.DisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-DisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.DisposablePropertyChangeNotifier.ThrowIfDisposed')
- [DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs')
  - [#ctor(isFinalizer)](#M-Gear-Components-DisposalNotificationEventArgs-#ctor-System-Boolean- 'Gear.Components.DisposalNotificationEventArgs.#ctor(System.Boolean)')
  - [IsFinalizer](#P-Gear-Components-DisposalNotificationEventArgs-IsFinalizer 'Gear.Components.DisposalNotificationEventArgs.IsFinalizer')
- [EnumerableExtensions](#T-Gear-Components-EnumerableExtensions 'Gear.Components.EnumerableExtensions')
  - [FindIndex\`\`1(source,predicate)](#M-Gear-Components-EnumerableExtensions-FindIndex``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}- 'Gear.Components.EnumerableExtensions.FindIndex``1(System.Collections.Generic.IEnumerable{``0},System.Predicate{``0})')
  - [FindIndicies\`\`1(source,predicate)](#M-Gear-Components-EnumerableExtensions-FindIndicies``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}- 'Gear.Components.EnumerableExtensions.FindIndicies``1(System.Collections.Generic.IEnumerable{``0},System.Predicate{``0})')
  - [FindLastIndex\`\`1(source,predicate)](#M-Gear-Components-EnumerableExtensions-FindLastIndex``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}- 'Gear.Components.EnumerableExtensions.FindLastIndex``1(System.Collections.Generic.IEnumerable{``0},System.Predicate{``0})')
  - [IndexOf\`\`1(source,item)](#M-Gear-Components-EnumerableExtensions-IndexOf``1-System-Collections-Generic-IEnumerable{``0},``0- 'Gear.Components.EnumerableExtensions.IndexOf``1(System.Collections.Generic.IEnumerable{``0},``0)')
  - [IndiciesOf\`\`1(source,item)](#M-Gear-Components-EnumerableExtensions-IndiciesOf``1-System-Collections-Generic-IEnumerable{``0},``0- 'Gear.Components.EnumerableExtensions.IndiciesOf``1(System.Collections.Generic.IEnumerable{``0},``0)')
  - [LastIndexOf\`\`1(source,item)](#M-Gear-Components-EnumerableExtensions-LastIndexOf``1-System-Collections-Generic-IEnumerable{``0},``0- 'Gear.Components.EnumerableExtensions.LastIndexOf``1(System.Collections.Generic.IEnumerable{``0},``0)')
  - [Repeat\`\`1(item,count)](#M-Gear-Components-EnumerableExtensions-Repeat``1-``0,System-Int32- 'Gear.Components.EnumerableExtensions.Repeat``1(``0,System.Int32)')
- [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')
  - [#ctor(elements)](#M-Gear-Components-EquatableList`1-#ctor-System-Collections-Generic-IReadOnlyList{`0}- 'Gear.Components.EquatableList`1.#ctor(System.Collections.Generic.IReadOnlyList{`0})')
  - [Count](#P-Gear-Components-EquatableList`1-Count 'Gear.Components.EquatableList`1.Count')
  - [Item](#P-Gear-Components-EquatableList`1-Item-System-Int32- 'Gear.Components.EquatableList`1.Item(System.Int32)')
  - [Equals(obj)](#M-Gear-Components-EquatableList`1-Equals-System-Object- 'Gear.Components.EquatableList`1.Equals(System.Object)')
  - [Equals(other)](#M-Gear-Components-EquatableList`1-Equals-Gear-Components-EquatableList{`0}- 'Gear.Components.EquatableList`1.Equals(Gear.Components.EquatableList{`0})')
  - [GetEnumerator()](#M-Gear-Components-EquatableList`1-GetEnumerator 'Gear.Components.EquatableList`1.GetEnumerator')
  - [GetHashCode()](#M-Gear-Components-EquatableList`1-GetHashCode 'Gear.Components.EquatableList`1.GetHashCode')
  - [op_Equality(a,b)](#M-Gear-Components-EquatableList`1-op_Equality-Gear-Components-EquatableList{`0},Gear-Components-EquatableList{`0}- 'Gear.Components.EquatableList`1.op_Equality(Gear.Components.EquatableList{`0},Gear.Components.EquatableList{`0})')
  - [op_Inequality(a,b)](#M-Gear-Components-EquatableList`1-op_Inequality-Gear-Components-EquatableList{`0},Gear-Components-EquatableList{`0}- 'Gear.Components.EquatableList`1.op_Inequality(Gear.Components.EquatableList{`0},Gear.Components.EquatableList{`0})')
- [ExceptionExtensions](#T-Gear-Components-ExceptionExtensions 'Gear.Components.ExceptionExtensions')
  - [GetFullDetails(ex)](#M-Gear-Components-ExceptionExtensions-GetFullDetails-System-Exception- 'Gear.Components.ExceptionExtensions.GetFullDetails(System.Exception)')
- [ExcludeFromCodeCoverageAttribute](#T-Gear-Components-ExcludeFromCodeCoverageAttribute 'Gear.Components.ExcludeFromCodeCoverageAttribute')
- [FastComparer](#T-Gear-Components-FastComparer 'Gear.Components.FastComparer')
  - [Type](#P-Gear-Components-FastComparer-Type 'Gear.Components.FastComparer.Type')
  - [Compare(x,y)](#M-Gear-Components-FastComparer-Compare-System-Object,System-Object- 'Gear.Components.FastComparer.Compare(System.Object,System.Object)')
  - [Create(type)](#M-Gear-Components-FastComparer-Create-System-Type- 'Gear.Components.FastComparer.Create(System.Type)')
- [FastDefault](#T-Gear-Components-FastDefault 'Gear.Components.FastDefault')
  - [Get(type)](#M-Gear-Components-FastDefault-Get-System-Type- 'Gear.Components.FastDefault.Get(System.Type)')
- [FastEqualityComparer](#T-Gear-Components-FastEqualityComparer 'Gear.Components.FastEqualityComparer')
  - [Type](#P-Gear-Components-FastEqualityComparer-Type 'Gear.Components.FastEqualityComparer.Type')
  - [Create(type)](#M-Gear-Components-FastEqualityComparer-Create-System-Type- 'Gear.Components.FastEqualityComparer.Create(System.Type)')
  - [Equals(x,y)](#M-Gear-Components-FastEqualityComparer-Equals-System-Object,System-Object- 'Gear.Components.FastEqualityComparer.Equals(System.Object,System.Object)')
  - [GetHashCode(obj)](#M-Gear-Components-FastEqualityComparer-GetHashCode-System-Object- 'Gear.Components.FastEqualityComparer.GetHashCode(System.Object)')
- [FastMethodInfo](#T-Gear-Components-FastMethodInfo 'Gear.Components.FastMethodInfo')
  - [#ctor(methodInfo)](#M-Gear-Components-FastMethodInfo-#ctor-System-Reflection-MethodInfo- 'Gear.Components.FastMethodInfo.#ctor(System.Reflection.MethodInfo)')
  - [MethodInfo](#P-Gear-Components-FastMethodInfo-MethodInfo 'Gear.Components.FastMethodInfo.MethodInfo')
  - [Invoke(instance,arguments)](#M-Gear-Components-FastMethodInfo-Invoke-System-Object,System-Object[]- 'Gear.Components.FastMethodInfo.Invoke(System.Object,System.Object[])')
- [GenericOperations](#T-Gear-Components-GenericOperations 'Gear.Components.GenericOperations')
  - [Add\`\`1(a,b)](#M-Gear-Components-GenericOperations-Add``1-``0,``0- 'Gear.Components.GenericOperations.Add``1(``0,``0)')
  - [Divide\`\`1(a,b)](#M-Gear-Components-GenericOperations-Divide``1-``0,``0- 'Gear.Components.GenericOperations.Divide``1(``0,``0)')
  - [Multiply\`\`1(a,b)](#M-Gear-Components-GenericOperations-Multiply``1-``0,``0- 'Gear.Components.GenericOperations.Multiply``1(``0,``0)')
  - [Subtract\`\`1(a,b)](#M-Gear-Components-GenericOperations-Subtract``1-``0,``0- 'Gear.Components.GenericOperations.Subtract``1(``0,``0)')
- [GenericOperations\`1](#T-Gear-Components-GenericOperations`1 'Gear.Components.GenericOperations`1')
  - [#ctor()](#M-Gear-Components-GenericOperations`1-#ctor 'Gear.Components.GenericOperations`1.#ctor')
  - [Add(a,b)](#M-Gear-Components-GenericOperations`1-Add-`0,`0- 'Gear.Components.GenericOperations`1.Add(`0,`0)')
  - [Divide(a,b)](#M-Gear-Components-GenericOperations`1-Divide-`0,`0- 'Gear.Components.GenericOperations`1.Divide(`0,`0)')
  - [Multiply(a,b)](#M-Gear-Components-GenericOperations`1-Multiply-`0,`0- 'Gear.Components.GenericOperations`1.Multiply(`0,`0)')
  - [Subtract(a,b)](#M-Gear-Components-GenericOperations`1-Subtract-`0,`0- 'Gear.Components.GenericOperations`1.Subtract(`0,`0)')
- [HashCodes](#T-Gear-Components-HashCodes 'Gear.Components.HashCodes')
  - [CombineElements\`\`1(source)](#M-Gear-Components-HashCodes-CombineElements``1-System-Collections-Generic-IEnumerable{``0}- 'Gear.Components.HashCodes.CombineElements``1(System.Collections.Generic.IEnumerable{``0})')
  - [CombineHashCodes(hashCodes)](#M-Gear-Components-HashCodes-CombineHashCodes-System-Int32[]- 'Gear.Components.HashCodes.CombineHashCodes(System.Int32[])')
  - [CombineObjects(objects)](#M-Gear-Components-HashCodes-CombineObjects-System-Object[]- 'Gear.Components.HashCodes.CombineObjects(System.Object[])')
- [IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-IAsyncDisposable-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.IAsyncDisposable.DisposeAsync(System.Threading.CancellationToken)')
- [IDisposeStatus](#T-Gear-Components-IDisposeStatus 'Gear.Components.IDisposeStatus')
  - [IsDisposed](#P-Gear-Components-IDisposeStatus-IsDisposed 'Gear.Components.IDisposeStatus.IsDisposed')
- [INotifyDictionaryChanged](#T-Gear-Components-INotifyDictionaryChanged 'Gear.Components.INotifyDictionaryChanged')
- [INotifyDictionaryChanged\`2](#T-Gear-Components-INotifyDictionaryChanged`2 'Gear.Components.INotifyDictionaryChanged`2')
- [INotifyDisposalOverridden](#T-Gear-Components-INotifyDisposalOverridden 'Gear.Components.INotifyDisposalOverridden')
- [INotifyDisposed](#T-Gear-Components-INotifyDisposed 'Gear.Components.INotifyDisposed')
- [INotifyDisposing](#T-Gear-Components-INotifyDisposing 'Gear.Components.INotifyDisposing')
- [INotifyGenericCollectionChanged\`1](#T-Gear-Components-INotifyGenericCollectionChanged`1 'Gear.Components.INotifyGenericCollectionChanged`1')
- [INotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-INotifyGenericCollectionChangedEventArgs`1 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1')
  - [Action](#P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-Action 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1.Action')
  - [NewItems](#P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-NewItems 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1.NewItems')
  - [NewStartingIndex](#P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-NewStartingIndex 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1.NewStartingIndex')
  - [OldItems](#P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-OldItems 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1.OldItems')
  - [OldStartingIndex](#P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-OldStartingIndex 'Gear.Components.INotifyGenericCollectionChangedEventArgs`1.OldStartingIndex')
- [IObservableRangeDictionary\`2](#T-Gear-Components-IObservableRangeDictionary`2 'Gear.Components.IObservableRangeDictionary`2')
- [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')
  - [Item](#P-Gear-Components-IRangeDictionary`2-Item-`0- 'Gear.Components.IRangeDictionary`2.Item(`0)')
  - [Keys](#P-Gear-Components-IRangeDictionary`2-Keys 'Gear.Components.IRangeDictionary`2.Keys')
  - [Values](#P-Gear-Components-IRangeDictionary`2-Values 'Gear.Components.IRangeDictionary`2.Values')
  - [AddRange(keyValuePairs)](#M-Gear-Components-IRangeDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.IRangeDictionary`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-IRangeDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.IRangeDictionary`2.AddRange(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ContainsKey(key)](#M-Gear-Components-IRangeDictionary`2-ContainsKey-`0- 'Gear.Components.IRangeDictionary`2.ContainsKey(`0)')
  - [GetRange(keys)](#M-Gear-Components-IRangeDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.IRangeDictionary`2.GetRange(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveAll(predicate)](#M-Gear-Components-IRangeDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}- 'Gear.Components.IRangeDictionary`2.RemoveAll(System.Func{`0,`1,System.Boolean})')
  - [RemoveRange(keys)](#M-Gear-Components-IRangeDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.IRangeDictionary`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(keyValuePairs)](#M-Gear-Components-IRangeDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.IRangeDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRange(removeKeys,newKeyValuePairs)](#M-Gear-Components-IRangeDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.IRangeDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Reset()](#M-Gear-Components-IRangeDictionary`2-Reset 'Gear.Components.IRangeDictionary`2.Reset')
  - [Reset(dictionary)](#M-Gear-Components-IRangeDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.IRangeDictionary`2.Reset(System.Collections.Generic.IDictionary{`0,`1})')
  - [TryGetValue(key,value)](#M-Gear-Components-IRangeDictionary`2-TryGetValue-`0,`1@- 'Gear.Components.IRangeDictionary`2.TryGetValue(`0,`1@)')
- [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized')
  - [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')
- [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')
  - [CountAsync](#P-Gear-Components-ISynchronizedObservableRangeDictionary`2-CountAsync 'Gear.Components.ISynchronizedObservableRangeDictionary`2.CountAsync')
  - [AddAsync(key,value)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddAsync-`0,`1- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.AddAsync(`0,`1)')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.AddRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.AddRangeAsync(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ClearAsync()](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ClearAsync 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ClearAsync')
  - [ContainsKeyAsync(key)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ContainsKeyAsync-`0- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ContainsKeyAsync(`0)')
  - [ContainsValueAsync(value)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ContainsValueAsync-`1- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ContainsValueAsync(`1)')
  - [GetRangeAsync(keys)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.GetRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [GetValueAsync(key)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-GetValueAsync-`0- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.GetValueAsync(`0)')
  - [RemoveAllAsync(predicate)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.RemoveAllAsync(System.Func{`0,`1,System.Boolean})')
  - [RemoveAsync(key)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveAsync-`0- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.RemoveAsync(`0)')
  - [RemoveRangeAsync(keys)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.RemoveRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRangeAsync(keyValuePairs)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRangeAsync(removeKeys,newKeyValuePairs)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ResetAsync()](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ResetAsync 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ResetAsync')
  - [ResetAsync(dictionary)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.ResetAsync(System.Collections.Generic.IDictionary{`0,`1})')
  - [SetValueAsync(key,value)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-SetValueAsync-`0,`1- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.SetValueAsync(`0,`1)')
  - [TryGetValueAsync(key)](#M-Gear-Components-ISynchronizedObservableRangeDictionary`2-TryGetValueAsync-`0- 'Gear.Components.ISynchronizedObservableRangeDictionary`2.TryGetValueAsync(`0)')
- [NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction')
  - [Add](#F-Gear-Components-NotifyDictionaryChangedAction-Add 'Gear.Components.NotifyDictionaryChangedAction.Add')
  - [Remove](#F-Gear-Components-NotifyDictionaryChangedAction-Remove 'Gear.Components.NotifyDictionaryChangedAction.Remove')
  - [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')
  - [Reset](#F-Gear-Components-NotifyDictionaryChangedAction-Reset 'Gear.Components.NotifyDictionaryChangedAction.Reset')
- [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')
  - [#ctor(action)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction)')
  - [#ctor(action,key,value)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,`0,`1- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,`0,`1)')
  - [#ctor(action,changedItem)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,System.Collections.Generic.KeyValuePair{`0,`1})')
  - [#ctor(action,changedItems)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [#ctor(action,key,newValue,oldValue)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,`0,`1,`1- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,`0,`1,`1)')
  - [#ctor(action,newItem,oldItem)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-KeyValuePair{`0,`1},System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,System.Collections.Generic.KeyValuePair{`0,`1},System.Collections.Generic.KeyValuePair{`0,`1})')
  - [#ctor(action,newItems,oldItems)](#M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.NotifyDictionaryChangedEventArgs`2.#ctor(Gear.Components.NotifyDictionaryChangedAction,System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Action](#P-Gear-Components-NotifyDictionaryChangedEventArgs`2-Action 'Gear.Components.NotifyDictionaryChangedEventArgs`2.Action')
  - [NewItems](#P-Gear-Components-NotifyDictionaryChangedEventArgs`2-NewItems 'Gear.Components.NotifyDictionaryChangedEventArgs`2.NewItems')
  - [OldItems](#P-Gear-Components-NotifyDictionaryChangedEventArgs`2-OldItems 'Gear.Components.NotifyDictionaryChangedEventArgs`2.OldItems')
- [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')
  - [#ctor(action)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction)')
  - [#ctor(action,changedItem)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,`0)')
  - [#ctor(action,changedItem,index)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,`0,System.Int32)')
  - [#ctor(action,changedItems)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,System.Collections.Generic.IEnumerable{`0})')
  - [#ctor(action,changedItems,startingIndex)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,System.Collections.Generic.IEnumerable{`0},System.Int32)')
  - [#ctor(action,newItem,oldItem)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,`0- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,`0,`0)')
  - [#ctor(action,newItem,oldItem,index)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,`0,System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,`0,`0,System.Int32)')
  - [#ctor(action,newItems,oldItems)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{`0})')
  - [#ctor(action,newItems,oldItems,startingIndex)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{`0},System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{`0},System.Int32)')
  - [#ctor(action,changedItem,index,oldIndex)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,System-Int32,System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,`0,System.Int32,System.Int32)')
  - [#ctor(action,changedItems,index,oldIndex)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Int32,System-Int32- 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.#ctor(System.Collections.Specialized.NotifyCollectionChangedAction,System.Collections.Generic.IEnumerable{`0},System.Int32,System.Int32)')
  - [Action](#P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-Action 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.Action')
  - [NewItems](#P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-NewItems 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.NewItems')
  - [NewStartingIndex](#P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-NewStartingIndex 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.NewStartingIndex')
  - [OldItems](#P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-OldItems 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.OldItems')
  - [OldStartingIndex](#P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-OldStartingIndex 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.OldStartingIndex')
  - [op_Explicit(e)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-op_Explicit-System-Collections-Specialized-NotifyCollectionChangedEventArgs-~Gear-Components-NotifyGenericCollectionChangedEventArgs{`0} 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.op_Explicit(System.Collections.Specialized.NotifyCollectionChangedEventArgs)~Gear.Components.NotifyGenericCollectionChangedEventArgs{`0}')
  - [op_Implicit(e)](#M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-op_Implicit-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}-~System-Collections-Specialized-NotifyCollectionChangedEventArgs 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1.op_Implicit(Gear.Components.NotifyGenericCollectionChangedEventArgs{`0})~System.Collections.Specialized.NotifyCollectionChangedEventArgs')
- [NotifyGenericCollectionChangedEventHandler\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventHandler`1 'Gear.Components.NotifyGenericCollectionChangedEventHandler`1')
- [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')
  - [#ctor()](#M-Gear-Components-ObservableDictionary`2-#ctor 'Gear.Components.ObservableDictionary`2.#ctor')
  - [#ctor(dictionary)](#M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.ObservableDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(comparer)](#M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.ObservableDictionary`2.#ctor(System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(capacity)](#M-Gear-Components-ObservableDictionary`2-#ctor-System-Int32- 'Gear.Components.ObservableDictionary`2.#ctor(System.Int32)')
  - [#ctor(dictionary,comparer)](#M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.ObservableDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(capacity,comparer)](#M-Gear-Components-ObservableDictionary`2-#ctor-System-Int32,System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.ObservableDictionary`2.#ctor(System.Int32,System.Collections.Generic.IEqualityComparer{`0})')
  - [Comparer](#P-Gear-Components-ObservableDictionary`2-Comparer 'Gear.Components.ObservableDictionary`2.Comparer')
  - [Count](#P-Gear-Components-ObservableDictionary`2-Count 'Gear.Components.ObservableDictionary`2.Count')
  - [DictionaryIsReadOnly](#P-Gear-Components-ObservableDictionary`2-DictionaryIsReadOnly 'Gear.Components.ObservableDictionary`2.DictionaryIsReadOnly')
  - [GenericCollectionIsReadOnly](#P-Gear-Components-ObservableDictionary`2-GenericCollectionIsReadOnly 'Gear.Components.ObservableDictionary`2.GenericCollectionIsReadOnly')
  - [IsCollectionSynchronized](#P-Gear-Components-ObservableDictionary`2-IsCollectionSynchronized 'Gear.Components.ObservableDictionary`2.IsCollectionSynchronized')
  - [IsFixedSize](#P-Gear-Components-ObservableDictionary`2-IsFixedSize 'Gear.Components.ObservableDictionary`2.IsFixedSize')
  - [Item](#P-Gear-Components-ObservableDictionary`2-Item-`0- 'Gear.Components.ObservableDictionary`2.Item(`0)')
  - [Keys](#P-Gear-Components-ObservableDictionary`2-Keys 'Gear.Components.ObservableDictionary`2.Keys')
  - [KeysCollection](#P-Gear-Components-ObservableDictionary`2-KeysCollection 'Gear.Components.ObservableDictionary`2.KeysCollection')
  - [KeysGenericCollection](#P-Gear-Components-ObservableDictionary`2-KeysGenericCollection 'Gear.Components.ObservableDictionary`2.KeysGenericCollection')
  - [KeysGenericEnumerable](#P-Gear-Components-ObservableDictionary`2-KeysGenericEnumerable 'Gear.Components.ObservableDictionary`2.KeysGenericEnumerable')
  - [SyncRoot](#P-Gear-Components-ObservableDictionary`2-SyncRoot 'Gear.Components.ObservableDictionary`2.SyncRoot')
  - [Values](#P-Gear-Components-ObservableDictionary`2-Values 'Gear.Components.ObservableDictionary`2.Values')
  - [ValuesCollection](#P-Gear-Components-ObservableDictionary`2-ValuesCollection 'Gear.Components.ObservableDictionary`2.ValuesCollection')
  - [ValuesGenericCollection](#P-Gear-Components-ObservableDictionary`2-ValuesGenericCollection 'Gear.Components.ObservableDictionary`2.ValuesGenericCollection')
  - [ValuesGenericEnumerable](#P-Gear-Components-ObservableDictionary`2-ValuesGenericEnumerable 'Gear.Components.ObservableDictionary`2.ValuesGenericEnumerable')
  - [Add(key,value)](#M-Gear-Components-ObservableDictionary`2-Add-`0,`1- 'Gear.Components.ObservableDictionary`2.Add(`0,`1)')
  - [Add(key,value)](#M-Gear-Components-ObservableDictionary`2-Add-System-Object,System-Object- 'Gear.Components.ObservableDictionary`2.Add(System.Object,System.Object)')
  - [Add(item)](#M-Gear-Components-ObservableDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableDictionary`2.Add(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-ObservableDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-ObservableDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.AddRange(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Clear()](#M-Gear-Components-ObservableDictionary`2-Clear 'Gear.Components.ObservableDictionary`2.Clear')
  - [Contains(key)](#M-Gear-Components-ObservableDictionary`2-Contains-System-Object- 'Gear.Components.ObservableDictionary`2.Contains(System.Object)')
  - [Contains(item)](#M-Gear-Components-ObservableDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableDictionary`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [ContainsKey(key)](#M-Gear-Components-ObservableDictionary`2-ContainsKey-`0- 'Gear.Components.ObservableDictionary`2.ContainsKey(`0)')
  - [ContainsValue(value)](#M-Gear-Components-ObservableDictionary`2-ContainsValue-`1- 'Gear.Components.ObservableDictionary`2.ContainsValue(`1)')
  - [CopyTo(array,index)](#M-Gear-Components-ObservableDictionary`2-CopyTo-System-Array,System-Int32- 'Gear.Components.ObservableDictionary`2.CopyTo(System.Array,System.Int32)')
  - [CopyTo(array,arrayIndex)](#M-Gear-Components-ObservableDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32- 'Gear.Components.ObservableDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)')
  - [GetDictionaryEnumerator()](#M-Gear-Components-ObservableDictionary`2-GetDictionaryEnumerator 'Gear.Components.ObservableDictionary`2.GetDictionaryEnumerator')
  - [GetEnumerator()](#M-Gear-Components-ObservableDictionary`2-GetEnumerator 'Gear.Components.ObservableDictionary`2.GetEnumerator')
  - [GetKeyValuePairEnumerator()](#M-Gear-Components-ObservableDictionary`2-GetKeyValuePairEnumerator 'Gear.Components.ObservableDictionary`2.GetKeyValuePairEnumerator')
  - [GetNonGenericEnumerator()](#M-Gear-Components-ObservableDictionary`2-GetNonGenericEnumerator 'Gear.Components.ObservableDictionary`2.GetNonGenericEnumerator')
  - [GetRange(keys)](#M-Gear-Components-ObservableDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ObservableDictionary`2.GetRange(System.Collections.Generic.IEnumerable{`0})')
  - [GetValue(key)](#M-Gear-Components-ObservableDictionary`2-GetValue-System-Object- 'Gear.Components.ObservableDictionary`2.GetValue(System.Object)')
  - [NotifyCountChanged()](#M-Gear-Components-ObservableDictionary`2-NotifyCountChanged 'Gear.Components.ObservableDictionary`2.NotifyCountChanged')
  - [NotifyCountChanging()](#M-Gear-Components-ObservableDictionary`2-NotifyCountChanging 'Gear.Components.ObservableDictionary`2.NotifyCountChanging')
  - [OnChanged(e)](#M-Gear-Components-ObservableDictionary`2-OnChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableDictionary`2.OnChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')
  - [OnCollectionChanged(e)](#M-Gear-Components-ObservableDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.ObservableDictionary`2.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)')
  - [OnDictionaryChanged(e)](#M-Gear-Components-ObservableDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableDictionary`2.OnDictionaryChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')
  - [OnDictionaryChangedBoxed(e)](#M-Gear-Components-ObservableDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}- 'Gear.Components.ObservableDictionary`2.OnDictionaryChangedBoxed(Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object})')
  - [OnGenericCollectionChanged(e)](#M-Gear-Components-ObservableDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Remove(key)](#M-Gear-Components-ObservableDictionary`2-Remove-`0- 'Gear.Components.ObservableDictionary`2.Remove(`0)')
  - [Remove(key)](#M-Gear-Components-ObservableDictionary`2-Remove-System-Object- 'Gear.Components.ObservableDictionary`2.Remove(System.Object)')
  - [Remove(item)](#M-Gear-Components-ObservableDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [RemoveAll(predicate)](#M-Gear-Components-ObservableDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}- 'Gear.Components.ObservableDictionary`2.RemoveAll(System.Func{`0,`1,System.Boolean})')
  - [RemoveRange(keys)](#M-Gear-Components-ObservableDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ObservableDictionary`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(keyValuePairs)](#M-Gear-Components-ObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRange(removeKeys,newKeyValuePairs)](#M-Gear-Components-ObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Reset()](#M-Gear-Components-ObservableDictionary`2-Reset 'Gear.Components.ObservableDictionary`2.Reset')
  - [Reset(dictionary)](#M-Gear-Components-ObservableDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.ObservableDictionary`2.Reset(System.Collections.Generic.IDictionary{`0,`1})')
  - [SetValue(key,value)](#M-Gear-Components-ObservableDictionary`2-SetValue-System-Object,System-Object- 'Gear.Components.ObservableDictionary`2.SetValue(System.Object,System.Object)')
  - [TryGetValue(key,value)](#M-Gear-Components-ObservableDictionary`2-TryGetValue-`0,`1@- 'Gear.Components.ObservableDictionary`2.TryGetValue(`0,`1@)')
  - [TryGetValue(key)](#M-Gear-Components-ObservableDictionary`2-TryGetValue-`0- 'Gear.Components.ObservableDictionary`2.TryGetValue(`0)')
- [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')
  - [#ctor()](#M-Gear-Components-ObservableSortedDictionary`2-#ctor 'Gear.Components.ObservableSortedDictionary`2.#ctor')
  - [#ctor(comparer)](#M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IComparer{`0}- 'Gear.Components.ObservableSortedDictionary`2.#ctor(System.Collections.Generic.IComparer{`0})')
  - [#ctor(dictionary)](#M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(dictionary,comparer)](#M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}- 'Gear.Components.ObservableSortedDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IComparer{`0})')
  - [Comparer](#P-Gear-Components-ObservableSortedDictionary`2-Comparer 'Gear.Components.ObservableSortedDictionary`2.Comparer')
  - [Count](#P-Gear-Components-ObservableSortedDictionary`2-Count 'Gear.Components.ObservableSortedDictionary`2.Count')
  - [DictionaryIsReadOnly](#P-Gear-Components-ObservableSortedDictionary`2-DictionaryIsReadOnly 'Gear.Components.ObservableSortedDictionary`2.DictionaryIsReadOnly')
  - [GenericCollectionIsReadOnly](#P-Gear-Components-ObservableSortedDictionary`2-GenericCollectionIsReadOnly 'Gear.Components.ObservableSortedDictionary`2.GenericCollectionIsReadOnly')
  - [IsCollectionSynchronized](#P-Gear-Components-ObservableSortedDictionary`2-IsCollectionSynchronized 'Gear.Components.ObservableSortedDictionary`2.IsCollectionSynchronized')
  - [IsFixedSize](#P-Gear-Components-ObservableSortedDictionary`2-IsFixedSize 'Gear.Components.ObservableSortedDictionary`2.IsFixedSize')
  - [Item](#P-Gear-Components-ObservableSortedDictionary`2-Item-`0- 'Gear.Components.ObservableSortedDictionary`2.Item(`0)')
  - [Keys](#P-Gear-Components-ObservableSortedDictionary`2-Keys 'Gear.Components.ObservableSortedDictionary`2.Keys')
  - [KeysCollection](#P-Gear-Components-ObservableSortedDictionary`2-KeysCollection 'Gear.Components.ObservableSortedDictionary`2.KeysCollection')
  - [KeysGenericCollection](#P-Gear-Components-ObservableSortedDictionary`2-KeysGenericCollection 'Gear.Components.ObservableSortedDictionary`2.KeysGenericCollection')
  - [KeysGenericEnumerable](#P-Gear-Components-ObservableSortedDictionary`2-KeysGenericEnumerable 'Gear.Components.ObservableSortedDictionary`2.KeysGenericEnumerable')
  - [SyncRoot](#P-Gear-Components-ObservableSortedDictionary`2-SyncRoot 'Gear.Components.ObservableSortedDictionary`2.SyncRoot')
  - [Values](#P-Gear-Components-ObservableSortedDictionary`2-Values 'Gear.Components.ObservableSortedDictionary`2.Values')
  - [ValuesCollection](#P-Gear-Components-ObservableSortedDictionary`2-ValuesCollection 'Gear.Components.ObservableSortedDictionary`2.ValuesCollection')
  - [ValuesGenericCollection](#P-Gear-Components-ObservableSortedDictionary`2-ValuesGenericCollection 'Gear.Components.ObservableSortedDictionary`2.ValuesGenericCollection')
  - [ValuesGenericEnumerable](#P-Gear-Components-ObservableSortedDictionary`2-ValuesGenericEnumerable 'Gear.Components.ObservableSortedDictionary`2.ValuesGenericEnumerable')
  - [Add(key,value)](#M-Gear-Components-ObservableSortedDictionary`2-Add-`0,`1- 'Gear.Components.ObservableSortedDictionary`2.Add(`0,`1)')
  - [Add(key,value)](#M-Gear-Components-ObservableSortedDictionary`2-Add-System-Object,System-Object- 'Gear.Components.ObservableSortedDictionary`2.Add(System.Object,System.Object)')
  - [Add(item)](#M-Gear-Components-ObservableSortedDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.Add(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-ObservableSortedDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-ObservableSortedDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.AddRange(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Clear()](#M-Gear-Components-ObservableSortedDictionary`2-Clear 'Gear.Components.ObservableSortedDictionary`2.Clear')
  - [Contains(key)](#M-Gear-Components-ObservableSortedDictionary`2-Contains-System-Object- 'Gear.Components.ObservableSortedDictionary`2.Contains(System.Object)')
  - [Contains(item)](#M-Gear-Components-ObservableSortedDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [ContainsKey(key)](#M-Gear-Components-ObservableSortedDictionary`2-ContainsKey-`0- 'Gear.Components.ObservableSortedDictionary`2.ContainsKey(`0)')
  - [ContainsValue(value)](#M-Gear-Components-ObservableSortedDictionary`2-ContainsValue-`1- 'Gear.Components.ObservableSortedDictionary`2.ContainsValue(`1)')
  - [CopyTo(array,index)](#M-Gear-Components-ObservableSortedDictionary`2-CopyTo-System-Array,System-Int32- 'Gear.Components.ObservableSortedDictionary`2.CopyTo(System.Array,System.Int32)')
  - [CopyTo(array,index)](#M-Gear-Components-ObservableSortedDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32- 'Gear.Components.ObservableSortedDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)')
  - [GetDictionaryEnumerator()](#M-Gear-Components-ObservableSortedDictionary`2-GetDictionaryEnumerator 'Gear.Components.ObservableSortedDictionary`2.GetDictionaryEnumerator')
  - [GetEnumerator()](#M-Gear-Components-ObservableSortedDictionary`2-GetEnumerator 'Gear.Components.ObservableSortedDictionary`2.GetEnumerator')
  - [GetKeyValuePairEnumerator()](#M-Gear-Components-ObservableSortedDictionary`2-GetKeyValuePairEnumerator 'Gear.Components.ObservableSortedDictionary`2.GetKeyValuePairEnumerator')
  - [GetNonGenericEnumerator()](#M-Gear-Components-ObservableSortedDictionary`2-GetNonGenericEnumerator 'Gear.Components.ObservableSortedDictionary`2.GetNonGenericEnumerator')
  - [GetRange(keys)](#M-Gear-Components-ObservableSortedDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ObservableSortedDictionary`2.GetRange(System.Collections.Generic.IEnumerable{`0})')
  - [GetValue(key)](#M-Gear-Components-ObservableSortedDictionary`2-GetValue-System-Object- 'Gear.Components.ObservableSortedDictionary`2.GetValue(System.Object)')
  - [NotifyCountChanged()](#M-Gear-Components-ObservableSortedDictionary`2-NotifyCountChanged 'Gear.Components.ObservableSortedDictionary`2.NotifyCountChanged')
  - [NotifyCountChanging()](#M-Gear-Components-ObservableSortedDictionary`2-NotifyCountChanging 'Gear.Components.ObservableSortedDictionary`2.NotifyCountChanging')
  - [OnChanged(e)](#M-Gear-Components-ObservableSortedDictionary`2-OnChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.OnChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')
  - [OnCollectionChanged(e)](#M-Gear-Components-ObservableSortedDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.ObservableSortedDictionary`2.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)')
  - [OnDictionaryChanged(e)](#M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.OnDictionaryChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')
  - [OnDictionaryChangedBoxed(e)](#M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}- 'Gear.Components.ObservableSortedDictionary`2.OnDictionaryChangedBoxed(Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object})')
  - [OnGenericCollectionChanged(e)](#M-Gear-Components-ObservableSortedDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Remove(key)](#M-Gear-Components-ObservableSortedDictionary`2-Remove-`0- 'Gear.Components.ObservableSortedDictionary`2.Remove(`0)')
  - [Remove(key)](#M-Gear-Components-ObservableSortedDictionary`2-Remove-System-Object- 'Gear.Components.ObservableSortedDictionary`2.Remove(System.Object)')
  - [Remove(item)](#M-Gear-Components-ObservableSortedDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [RemoveAll(predicate)](#M-Gear-Components-ObservableSortedDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}- 'Gear.Components.ObservableSortedDictionary`2.RemoveAll(System.Func{`0,`1,System.Boolean})')
  - [RemoveRange(keys)](#M-Gear-Components-ObservableSortedDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.ObservableSortedDictionary`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(keyValuePairs)](#M-Gear-Components-ObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRange(removeKeys,newKeyValuePairs)](#M-Gear-Components-ObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Reset()](#M-Gear-Components-ObservableSortedDictionary`2-Reset 'Gear.Components.ObservableSortedDictionary`2.Reset')
  - [Reset(dictionary)](#M-Gear-Components-ObservableSortedDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.Reset(System.Collections.Generic.IDictionary{`0,`1})')
  - [SetValue(key,value)](#M-Gear-Components-ObservableSortedDictionary`2-SetValue-System-Object,System-Object- 'Gear.Components.ObservableSortedDictionary`2.SetValue(System.Object,System.Object)')
  - [TryGetValue(key,value)](#M-Gear-Components-ObservableSortedDictionary`2-TryGetValue-`0,`1@- 'Gear.Components.ObservableSortedDictionary`2.TryGetValue(`0,`1@)')
  - [TryGetValue(key)](#M-Gear-Components-ObservableSortedDictionary`2-TryGetValue-`0- 'Gear.Components.ObservableSortedDictionary`2.TryGetValue(`0)')
- [OverridableAsyncDisposable](#T-Gear-Components-OverridableAsyncDisposable 'Gear.Components.OverridableAsyncDisposable')
  - [IsDisposed](#P-Gear-Components-OverridableAsyncDisposable-IsDisposed 'Gear.Components.OverridableAsyncDisposable.IsDisposed')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-OverridableAsyncDisposable-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.OverridableAsyncDisposable.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-OverridableAsyncDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.OverridableAsyncDisposable.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-OverridableAsyncDisposable-Finalize 'Gear.Components.OverridableAsyncDisposable.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableAsyncDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposable.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableAsyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableAsyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableAsyncDisposable-ThrowIfDisposed 'Gear.Components.OverridableAsyncDisposable.ThrowIfDisposed')
- [OverridableAsyncDisposablePropertyChangeNotifier](#T-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.IsDisposed')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-Finalize 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.ThrowIfDisposed')
- [OverridableDisposable](#T-Gear-Components-OverridableDisposable 'Gear.Components.OverridableDisposable')
  - [IsDisposed](#P-Gear-Components-OverridableDisposable-IsDisposed 'Gear.Components.OverridableDisposable.IsDisposed')
  - [Dispose()](#M-Gear-Components-OverridableDisposable-Dispose 'Gear.Components.OverridableDisposable.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-OverridableDisposable-Dispose-System-Boolean- 'Gear.Components.OverridableDisposable.Dispose(System.Boolean)')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-OverridableDisposable-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.OverridableDisposable.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-OverridableDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.OverridableDisposable.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-OverridableDisposable-Finalize 'Gear.Components.OverridableDisposable.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposable.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableDisposable-ThrowIfDisposed 'Gear.Components.OverridableDisposable.ThrowIfDisposed')
- [OverridableDisposablePropertyChangeNotifier](#T-Gear-Components-OverridableDisposablePropertyChangeNotifier 'Gear.Components.OverridableDisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-OverridableDisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.OverridableDisposablePropertyChangeNotifier.IsDisposed')
  - [Dispose()](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Dispose 'Gear.Components.OverridableDisposablePropertyChangeNotifier.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Dispose-System-Boolean- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.Dispose(System.Boolean)')
  - [DisposeAsync(cancellationToken)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.DisposeAsync(System.Threading.CancellationToken)')
  - [DisposeAsync(disposing,cancellationToken)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.DisposeAsync(System.Boolean,System.Threading.CancellationToken)')
  - [Finalize()](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Finalize 'Gear.Components.OverridableDisposablePropertyChangeNotifier.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableDisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableDisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.OverridableDisposablePropertyChangeNotifier.ThrowIfDisposed')
- [OverridableSyncDisposable](#T-Gear-Components-OverridableSyncDisposable 'Gear.Components.OverridableSyncDisposable')
  - [IsDisposed](#P-Gear-Components-OverridableSyncDisposable-IsDisposed 'Gear.Components.OverridableSyncDisposable.IsDisposed')
  - [Dispose()](#M-Gear-Components-OverridableSyncDisposable-Dispose 'Gear.Components.OverridableSyncDisposable.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-OverridableSyncDisposable-Dispose-System-Boolean- 'Gear.Components.OverridableSyncDisposable.Dispose(System.Boolean)')
  - [Finalize()](#M-Gear-Components-OverridableSyncDisposable-Finalize 'Gear.Components.OverridableSyncDisposable.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableSyncDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposable.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableSyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableSyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableSyncDisposable-ThrowIfDisposed 'Gear.Components.OverridableSyncDisposable.ThrowIfDisposed')
- [OverridableSyncDisposablePropertyChangeNotifier](#T-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.IsDisposed')
  - [Dispose()](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Dispose 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Dispose-System-Boolean- 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.Dispose(System.Boolean)')
  - [Finalize()](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Finalize 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.Finalize')
  - [OnDisposalOverridden(e)](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.OnDisposalOverridden(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposed(e)](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.ThrowIfDisposed')
- [PropertyChangeNotifier](#T-Gear-Components-PropertyChangeNotifier 'Gear.Components.PropertyChangeNotifier')
  - [OnPropertyChanged(e)](#M-Gear-Components-PropertyChangeNotifier-OnPropertyChanged-System-ComponentModel-PropertyChangedEventArgs- 'Gear.Components.PropertyChangeNotifier.OnPropertyChanged(System.ComponentModel.PropertyChangedEventArgs)')
  - [OnPropertyChanged(propertyName)](#M-Gear-Components-PropertyChangeNotifier-OnPropertyChanged-System-String- 'Gear.Components.PropertyChangeNotifier.OnPropertyChanged(System.String)')
  - [OnPropertyChanging(e)](#M-Gear-Components-PropertyChangeNotifier-OnPropertyChanging-System-ComponentModel-PropertyChangingEventArgs- 'Gear.Components.PropertyChangeNotifier.OnPropertyChanging(System.ComponentModel.PropertyChangingEventArgs)')
  - [OnPropertyChanging(propertyName)](#M-Gear-Components-PropertyChangeNotifier-OnPropertyChanging-System-String- 'Gear.Components.PropertyChangeNotifier.OnPropertyChanging(System.String)')
  - [SetBackedProperty\`\`1(backingField,value,propertyName)](#M-Gear-Components-PropertyChangeNotifier-SetBackedProperty``1-``0@,``0,System-String- 'Gear.Components.PropertyChangeNotifier.SetBackedProperty``1(``0@,``0,System.String)')
  - [SetBackedProperty\`\`1(backingField,value,propertyName)](#M-Gear-Components-PropertyChangeNotifier-SetBackedProperty``1-``0@,``0@,System-String- 'Gear.Components.PropertyChangeNotifier.SetBackedProperty``1(``0@,``0@,System.String)')
- [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')
  - [#ctor()](#M-Gear-Components-RangeObservableCollection`1-#ctor 'Gear.Components.RangeObservableCollection`1.#ctor')
  - [#ctor(collection)](#M-Gear-Components-RangeObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.#ctor(System.Collections.Generic.IEnumerable{`0})')
  - [AddRange(items)](#M-Gear-Components-RangeObservableCollection`1-AddRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.AddRange(System.Collections.Generic.IEnumerable{`0})')
  - [AddRange(items)](#M-Gear-Components-RangeObservableCollection`1-AddRange-System-Collections-Generic-IList{`0}- 'Gear.Components.RangeObservableCollection`1.AddRange(System.Collections.Generic.IList{`0})')
  - [GetAndRemoveAt(index)](#M-Gear-Components-RangeObservableCollection`1-GetAndRemoveAt-System-Int32- 'Gear.Components.RangeObservableCollection`1.GetAndRemoveAt(System.Int32)')
  - [GetRange(index,count)](#M-Gear-Components-RangeObservableCollection`1-GetRange-System-Int32,System-Int32- 'Gear.Components.RangeObservableCollection`1.GetRange(System.Int32,System.Int32)')
  - [InsertRange(index,items)](#M-Gear-Components-RangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.InsertRange(System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [InsertRange(index,items)](#M-Gear-Components-RangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.RangeObservableCollection`1.InsertRange(System.Int32,System.Collections.Generic.IList{`0})')
  - [MoveRange(oldStartIndex,newStartIndex,count)](#M-Gear-Components-RangeObservableCollection`1-MoveRange-System-Int32,System-Int32,System-Int32- 'Gear.Components.RangeObservableCollection`1.MoveRange(System.Int32,System.Int32,System.Int32)')
  - [OnCollectionChanged(e)](#M-Gear-Components-RangeObservableCollection`1-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.RangeObservableCollection`1.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)')
  - [OnGenericCollectionChanged(e)](#M-Gear-Components-RangeObservableCollection`1-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}- 'Gear.Components.RangeObservableCollection`1.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{`0})')
  - [RemoveAll(predicate)](#M-Gear-Components-RangeObservableCollection`1-RemoveAll-System-Func{`0,System-Boolean}- 'Gear.Components.RangeObservableCollection`1.RemoveAll(System.Func{`0,System.Boolean})')
  - [RemoveRange(items)](#M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveRange(items)](#M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Collections-Generic-IList{`0}- 'Gear.Components.RangeObservableCollection`1.RemoveRange(System.Collections.Generic.IList{`0})')
  - [RemoveRange(index,count)](#M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Int32,System-Int32- 'Gear.Components.RangeObservableCollection`1.RemoveRange(System.Int32,System.Int32)')
  - [Replace(index,item)](#M-Gear-Components-RangeObservableCollection`1-Replace-System-Int32,`0- 'Gear.Components.RangeObservableCollection`1.Replace(System.Int32,`0)')
  - [ReplaceAll(items)](#M-Gear-Components-RangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.ReplaceAll(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceAll(items)](#M-Gear-Components-RangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IList{`0}- 'Gear.Components.RangeObservableCollection`1.ReplaceAll(System.Collections.Generic.IList{`0})')
  - [ReplaceRange(index,count,collection)](#M-Gear-Components-RangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.ReplaceRange(System.Int32,System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(index,count,list)](#M-Gear-Components-RangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.RangeObservableCollection`1.ReplaceRange(System.Int32,System.Int32,System.Collections.Generic.IList{`0})')
  - [Reset(newCollection)](#M-Gear-Components-RangeObservableCollection`1-Reset-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.RangeObservableCollection`1.Reset(System.Collections.Generic.IEnumerable{`0})')
- [SyncDisposable](#T-Gear-Components-SyncDisposable 'Gear.Components.SyncDisposable')
  - [IsDisposed](#P-Gear-Components-SyncDisposable-IsDisposed 'Gear.Components.SyncDisposable.IsDisposed')
  - [Dispose()](#M-Gear-Components-SyncDisposable-Dispose 'Gear.Components.SyncDisposable.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-SyncDisposable-Dispose-System-Boolean- 'Gear.Components.SyncDisposable.Dispose(System.Boolean)')
  - [Finalize()](#M-Gear-Components-SyncDisposable-Finalize 'Gear.Components.SyncDisposable.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-SyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.SyncDisposable.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-SyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.SyncDisposable.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-SyncDisposable-ThrowIfDisposed 'Gear.Components.SyncDisposable.ThrowIfDisposed')
- [SyncDisposablePropertyChangeNotifier](#T-Gear-Components-SyncDisposablePropertyChangeNotifier 'Gear.Components.SyncDisposablePropertyChangeNotifier')
  - [IsDisposed](#P-Gear-Components-SyncDisposablePropertyChangeNotifier-IsDisposed 'Gear.Components.SyncDisposablePropertyChangeNotifier.IsDisposed')
  - [Dispose()](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-Dispose 'Gear.Components.SyncDisposablePropertyChangeNotifier.Dispose')
  - [Dispose(disposing)](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-Dispose-System-Boolean- 'Gear.Components.SyncDisposablePropertyChangeNotifier.Dispose(System.Boolean)')
  - [Finalize()](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-Finalize 'Gear.Components.SyncDisposablePropertyChangeNotifier.Finalize')
  - [OnDisposed(e)](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.SyncDisposablePropertyChangeNotifier.OnDisposed(Gear.Components.DisposalNotificationEventArgs)')
  - [OnDisposing(e)](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs- 'Gear.Components.SyncDisposablePropertyChangeNotifier.OnDisposing(Gear.Components.DisposalNotificationEventArgs)')
  - [ThrowIfDisposed()](#M-Gear-Components-SyncDisposablePropertyChangeNotifier-ThrowIfDisposed 'Gear.Components.SyncDisposablePropertyChangeNotifier.ThrowIfDisposed')
- [Synchronization](#T-Gear-Components-Synchronization 'Gear.Components.Synchronization')
  - [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')
- [SynchronizedExtensions](#T-Gear-Components-SynchronizedExtensions 'Gear.Components.SynchronizedExtensions')
  - [Execute(synchronizationContext,action)](#M-Gear-Components-SynchronizedExtensions-Execute-System-Threading-SynchronizationContext,System-Action- 'Gear.Components.SynchronizedExtensions.Execute(System.Threading.SynchronizationContext,System.Action)')
  - [Execute(synchronizable,action)](#M-Gear-Components-SynchronizedExtensions-Execute-Gear-Components-ISynchronized,System-Action- 'Gear.Components.SynchronizedExtensions.Execute(Gear.Components.ISynchronized,System.Action)')
  - [Execute\`\`1(synchronizationContext,func)](#M-Gear-Components-SynchronizedExtensions-Execute``1-System-Threading-SynchronizationContext,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.Execute``1(System.Threading.SynchronizationContext,System.Func{``0})')
  - [Execute\`\`1(synchronizable,func)](#M-Gear-Components-SynchronizedExtensions-Execute``1-Gear-Components-ISynchronized,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.Execute``1(Gear.Components.ISynchronized,System.Func{``0})')
  - [ExecuteAsync(synchronizationContext,action)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync-System-Threading-SynchronizationContext,System-Action- 'Gear.Components.SynchronizedExtensions.ExecuteAsync(System.Threading.SynchronizationContext,System.Action)')
  - [ExecuteAsync(synchronizable,action)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync-Gear-Components-ISynchronized,System-Action- 'Gear.Components.SynchronizedExtensions.ExecuteAsync(Gear.Components.ISynchronized,System.Action)')
  - [ExecuteAsync(synchronizationContext,asyncAction)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync-System-Threading-SynchronizationContext,System-Func{System-Threading-Tasks-Task}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync(System.Threading.SynchronizationContext,System.Func{System.Threading.Tasks.Task})')
  - [ExecuteAsync(synchronizable,asyncAction)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync(Gear.Components.ISynchronized,System.Func{System.Threading.Tasks.Task})')
  - [ExecuteAsync\`\`1(synchronizationContext,func)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-System-Threading-SynchronizationContext,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync``1(System.Threading.SynchronizationContext,System.Func{``0})')
  - [ExecuteAsync\`\`1(synchronizable,func)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-Gear-Components-ISynchronized,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync``1(Gear.Components.ISynchronized,System.Func{``0})')
  - [ExecuteAsync\`\`1(synchronizationContext,asyncFunc)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-System-Threading-SynchronizationContext,System-Func{System-Threading-Tasks-Task{``0}}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync``1(System.Threading.SynchronizationContext,System.Func{System.Threading.Tasks.Task{``0}})')
  - [ExecuteAsync\`\`1(synchronizable,asyncFunc)](#M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task{``0}}- 'Gear.Components.SynchronizedExtensions.ExecuteAsync``1(Gear.Components.ISynchronized,System.Func{System.Threading.Tasks.Task{``0}})')
  - [SequentialExecute(synchronizable,action)](#M-Gear-Components-SynchronizedExtensions-SequentialExecute-Gear-Components-ISynchronized,System-Action- 'Gear.Components.SynchronizedExtensions.SequentialExecute(Gear.Components.ISynchronized,System.Action)')
  - [SequentialExecute\`\`1(synchronizable,func)](#M-Gear-Components-SynchronizedExtensions-SequentialExecute``1-Gear-Components-ISynchronized,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.SequentialExecute``1(Gear.Components.ISynchronized,System.Func{``0})')
  - [SequentialExecuteAsync(synchronizable,action)](#M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync-Gear-Components-ISynchronized,System-Action- 'Gear.Components.SynchronizedExtensions.SequentialExecuteAsync(Gear.Components.ISynchronized,System.Action)')
  - [SequentialExecuteAsync(synchronizable,asyncAction)](#M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task}- 'Gear.Components.SynchronizedExtensions.SequentialExecuteAsync(Gear.Components.ISynchronized,System.Func{System.Threading.Tasks.Task})')
  - [SequentialExecuteAsync\`\`1(synchronizable,func)](#M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync``1-Gear-Components-ISynchronized,System-Func{``0}- 'Gear.Components.SynchronizedExtensions.SequentialExecuteAsync``1(Gear.Components.ISynchronized,System.Func{``0})')
  - [SequentialExecuteAsync\`\`1(synchronizable,asyncFunc)](#M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync``1-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task{``0}}- 'Gear.Components.SynchronizedExtensions.SequentialExecuteAsync``1(Gear.Components.ISynchronized,System.Func{System.Threading.Tasks.Task{``0}})')
- [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')
  - [#ctor()](#M-Gear-Components-SynchronizedObservableCollection`1-#ctor 'Gear.Components.SynchronizedObservableCollection`1.#ctor')
  - [#ctor(collection)](#M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableCollection`1.#ctor(System.Collections.Generic.IEnumerable{`0})')
  - [#ctor(synchronizationContext)](#M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Threading-SynchronizationContext- 'Gear.Components.SynchronizedObservableCollection`1.#ctor(System.Threading.SynchronizationContext)')
  - [#ctor(synchronizationContext,collection)](#M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableCollection`1.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IEnumerable{`0})')
  - [CountAsync](#P-Gear-Components-SynchronizedObservableCollection`1-CountAsync 'Gear.Components.SynchronizedObservableCollection`1.CountAsync')
  - [Item](#P-Gear-Components-SynchronizedObservableCollection`1-Item-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.Item(System.Int32)')
  - [SynchronizationContext](#P-Gear-Components-SynchronizedObservableCollection`1-SynchronizationContext 'Gear.Components.SynchronizedObservableCollection`1.SynchronizationContext')
  - [AddAsync(item)](#M-Gear-Components-SynchronizedObservableCollection`1-AddAsync-`0- 'Gear.Components.SynchronizedObservableCollection`1.AddAsync(`0)')
  - [ClearAsync()](#M-Gear-Components-SynchronizedObservableCollection`1-ClearAsync 'Gear.Components.SynchronizedObservableCollection`1.ClearAsync')
  - [ClearItems()](#M-Gear-Components-SynchronizedObservableCollection`1-ClearItems 'Gear.Components.SynchronizedObservableCollection`1.ClearItems')
  - [ContainsAsync(item)](#M-Gear-Components-SynchronizedObservableCollection`1-ContainsAsync-`0- 'Gear.Components.SynchronizedObservableCollection`1.ContainsAsync(`0)')
  - [CopyToAsync(array,index)](#M-Gear-Components-SynchronizedObservableCollection`1-CopyToAsync-`0[],System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.CopyToAsync(`0[],System.Int32)')
  - [GetAndRemoveAt(index)](#M-Gear-Components-SynchronizedObservableCollection`1-GetAndRemoveAt-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.GetAndRemoveAt(System.Int32)')
  - [GetAndRemoveAtAsync(index)](#M-Gear-Components-SynchronizedObservableCollection`1-GetAndRemoveAtAsync-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.GetAndRemoveAtAsync(System.Int32)')
  - [GetItemAsync(index)](#M-Gear-Components-SynchronizedObservableCollection`1-GetItemAsync-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.GetItemAsync(System.Int32)')
  - [IndexOfAsync(item)](#M-Gear-Components-SynchronizedObservableCollection`1-IndexOfAsync-`0- 'Gear.Components.SynchronizedObservableCollection`1.IndexOfAsync(`0)')
  - [InsertAsync(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-InsertAsync-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.InsertAsync(System.Int32,`0)')
  - [InsertItem(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-InsertItem-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.InsertItem(System.Int32,`0)')
  - [MoveAsync(oldIndex,newIndex)](#M-Gear-Components-SynchronizedObservableCollection`1-MoveAsync-System-Int32,System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.MoveAsync(System.Int32,System.Int32)')
  - [MoveItem(oldIndex,newIndex)](#M-Gear-Components-SynchronizedObservableCollection`1-MoveItem-System-Int32,System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.MoveItem(System.Int32,System.Int32)')
  - [OnCollectionChanged(e)](#M-Gear-Components-SynchronizedObservableCollection`1-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.SynchronizedObservableCollection`1.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)')
  - [OnGenericCollectionChanged(e)](#M-Gear-Components-SynchronizedObservableCollection`1-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}- 'Gear.Components.SynchronizedObservableCollection`1.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{`0})')
  - [RemoveAsync(item)](#M-Gear-Components-SynchronizedObservableCollection`1-RemoveAsync-`0- 'Gear.Components.SynchronizedObservableCollection`1.RemoveAsync(`0)')
  - [RemoveAtAsync(index)](#M-Gear-Components-SynchronizedObservableCollection`1-RemoveAtAsync-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.RemoveAtAsync(System.Int32)')
  - [RemoveItem(index)](#M-Gear-Components-SynchronizedObservableCollection`1-RemoveItem-System-Int32- 'Gear.Components.SynchronizedObservableCollection`1.RemoveItem(System.Int32)')
  - [Replace(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-Replace-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.Replace(System.Int32,`0)')
  - [ReplaceAsync(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-ReplaceAsync-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.ReplaceAsync(System.Int32,`0)')
  - [SetItem(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-SetItem-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.SetItem(System.Int32,`0)')
  - [SetItemAsync(index,item)](#M-Gear-Components-SynchronizedObservableCollection`1-SetItemAsync-System-Int32,`0- 'Gear.Components.SynchronizedObservableCollection`1.SetItemAsync(System.Int32,`0)')
- [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')
  - [#ctor()](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor 'Gear.Components.SynchronizedObservableDictionary`2.#ctor')
  - [#ctor(dictionary)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(capacity)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Int32- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Int32)')
  - [#ctor(dictionary,comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(capacity,comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Int32,System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Int32,System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(synchronizationContext)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext)')
  - [#ctor(synchronizationContext,dictionary)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(synchronizationContext,comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(synchronizationContext,capacity)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Int32- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Int32)')
  - [#ctor(synchronizationContext,dictionary,comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IEqualityComparer{`0})')
  - [#ctor(synchronizationContext,capacity,comparer)](#M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Int32,System-Collections-Generic-IEqualityComparer{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Int32,System.Collections.Generic.IEqualityComparer{`0})')
  - [Comparer](#P-Gear-Components-SynchronizedObservableDictionary`2-Comparer 'Gear.Components.SynchronizedObservableDictionary`2.Comparer')
  - [ComparerAsync](#P-Gear-Components-SynchronizedObservableDictionary`2-ComparerAsync 'Gear.Components.SynchronizedObservableDictionary`2.ComparerAsync')
  - [Count](#P-Gear-Components-SynchronizedObservableDictionary`2-Count 'Gear.Components.SynchronizedObservableDictionary`2.Count')
  - [CountAsync](#P-Gear-Components-SynchronizedObservableDictionary`2-CountAsync 'Gear.Components.SynchronizedObservableDictionary`2.CountAsync')
  - [DictionaryIsReadOnly](#P-Gear-Components-SynchronizedObservableDictionary`2-DictionaryIsReadOnly 'Gear.Components.SynchronizedObservableDictionary`2.DictionaryIsReadOnly')
  - [GenericCollectionIsReadOnly](#P-Gear-Components-SynchronizedObservableDictionary`2-GenericCollectionIsReadOnly 'Gear.Components.SynchronizedObservableDictionary`2.GenericCollectionIsReadOnly')
  - [IsCollectionSynchronized](#P-Gear-Components-SynchronizedObservableDictionary`2-IsCollectionSynchronized 'Gear.Components.SynchronizedObservableDictionary`2.IsCollectionSynchronized')
  - [IsFixedSize](#P-Gear-Components-SynchronizedObservableDictionary`2-IsFixedSize 'Gear.Components.SynchronizedObservableDictionary`2.IsFixedSize')
  - [Item](#P-Gear-Components-SynchronizedObservableDictionary`2-Item-`0- 'Gear.Components.SynchronizedObservableDictionary`2.Item(`0)')
  - [Keys](#P-Gear-Components-SynchronizedObservableDictionary`2-Keys 'Gear.Components.SynchronizedObservableDictionary`2.Keys')
  - [KeysCollection](#P-Gear-Components-SynchronizedObservableDictionary`2-KeysCollection 'Gear.Components.SynchronizedObservableDictionary`2.KeysCollection')
  - [KeysGenericCollection](#P-Gear-Components-SynchronizedObservableDictionary`2-KeysGenericCollection 'Gear.Components.SynchronizedObservableDictionary`2.KeysGenericCollection')
  - [KeysGenericEnumerable](#P-Gear-Components-SynchronizedObservableDictionary`2-KeysGenericEnumerable 'Gear.Components.SynchronizedObservableDictionary`2.KeysGenericEnumerable')
  - [SynchronizationContext](#P-Gear-Components-SynchronizedObservableDictionary`2-SynchronizationContext 'Gear.Components.SynchronizedObservableDictionary`2.SynchronizationContext')
  - [SyncRoot](#P-Gear-Components-SynchronizedObservableDictionary`2-SyncRoot 'Gear.Components.SynchronizedObservableDictionary`2.SyncRoot')
  - [Values](#P-Gear-Components-SynchronizedObservableDictionary`2-Values 'Gear.Components.SynchronizedObservableDictionary`2.Values')
  - [ValuesCollection](#P-Gear-Components-SynchronizedObservableDictionary`2-ValuesCollection 'Gear.Components.SynchronizedObservableDictionary`2.ValuesCollection')
  - [ValuesGenericCollection](#P-Gear-Components-SynchronizedObservableDictionary`2-ValuesGenericCollection 'Gear.Components.SynchronizedObservableDictionary`2.ValuesGenericCollection')
  - [ValuesGenericEnumerable](#P-Gear-Components-SynchronizedObservableDictionary`2-ValuesGenericEnumerable 'Gear.Components.SynchronizedObservableDictionary`2.ValuesGenericEnumerable')
  - [Add(key,value)](#M-Gear-Components-SynchronizedObservableDictionary`2-Add-`0,`1- 'Gear.Components.SynchronizedObservableDictionary`2.Add(`0,`1)')
  - [Add(key,value)](#M-Gear-Components-SynchronizedObservableDictionary`2-Add-System-Object,System-Object- 'Gear.Components.SynchronizedObservableDictionary`2.Add(System.Object,System.Object)')
  - [Add(item)](#M-Gear-Components-SynchronizedObservableDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.Add(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [AddAsync(key,value)](#M-Gear-Components-SynchronizedObservableDictionary`2-AddAsync-`0,`1- 'Gear.Components.SynchronizedObservableDictionary`2.AddAsync(`0,`1)')
  - [AddRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.AddRange(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.AddRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.AddRangeAsync(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Clear()](#M-Gear-Components-SynchronizedObservableDictionary`2-Clear 'Gear.Components.SynchronizedObservableDictionary`2.Clear')
  - [ClearAsync()](#M-Gear-Components-SynchronizedObservableDictionary`2-ClearAsync 'Gear.Components.SynchronizedObservableDictionary`2.ClearAsync')
  - [Contains(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-Contains-System-Object- 'Gear.Components.SynchronizedObservableDictionary`2.Contains(System.Object)')
  - [Contains(item)](#M-Gear-Components-SynchronizedObservableDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [ContainsKey(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-ContainsKey-`0- 'Gear.Components.SynchronizedObservableDictionary`2.ContainsKey(`0)')
  - [ContainsKeyAsync(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-ContainsKeyAsync-`0- 'Gear.Components.SynchronizedObservableDictionary`2.ContainsKeyAsync(`0)')
  - [ContainsValue(value)](#M-Gear-Components-SynchronizedObservableDictionary`2-ContainsValue-`1- 'Gear.Components.SynchronizedObservableDictionary`2.ContainsValue(`1)')
  - [ContainsValueAsync(value)](#M-Gear-Components-SynchronizedObservableDictionary`2-ContainsValueAsync-`1- 'Gear.Components.SynchronizedObservableDictionary`2.ContainsValueAsync(`1)')
  - [CopyTo(array,index)](#M-Gear-Components-SynchronizedObservableDictionary`2-CopyTo-System-Array,System-Int32- 'Gear.Components.SynchronizedObservableDictionary`2.CopyTo(System.Array,System.Int32)')
  - [CopyTo(array,arrayIndex)](#M-Gear-Components-SynchronizedObservableDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32- 'Gear.Components.SynchronizedObservableDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)')
  - [GetDictionaryEnumerator()](#M-Gear-Components-SynchronizedObservableDictionary`2-GetDictionaryEnumerator 'Gear.Components.SynchronizedObservableDictionary`2.GetDictionaryEnumerator')
  - [GetEnumerator()](#M-Gear-Components-SynchronizedObservableDictionary`2-GetEnumerator 'Gear.Components.SynchronizedObservableDictionary`2.GetEnumerator')
  - [GetKeyValuePairEnumerator()](#M-Gear-Components-SynchronizedObservableDictionary`2-GetKeyValuePairEnumerator 'Gear.Components.SynchronizedObservableDictionary`2.GetKeyValuePairEnumerator')
  - [GetNonGenericEnumerator()](#M-Gear-Components-SynchronizedObservableDictionary`2-GetNonGenericEnumerator 'Gear.Components.SynchronizedObservableDictionary`2.GetNonGenericEnumerator')
  - [GetRange(keys)](#M-Gear-Components-SynchronizedObservableDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.GetRange(System.Collections.Generic.IEnumerable{`0})')
  - [GetRangeAsync(keys)](#M-Gear-Components-SynchronizedObservableDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.GetRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [GetValue(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-GetValue-System-Object- 'Gear.Components.SynchronizedObservableDictionary`2.GetValue(System.Object)')
  - [GetValueAsync(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-GetValueAsync-`0- 'Gear.Components.SynchronizedObservableDictionary`2.GetValueAsync(`0)')
  - [Remove(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-Remove-`0- 'Gear.Components.SynchronizedObservableDictionary`2.Remove(`0)')
  - [Remove(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-Remove-System-Object- 'Gear.Components.SynchronizedObservableDictionary`2.Remove(System.Object)')
  - [Remove(item)](#M-Gear-Components-SynchronizedObservableDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [RemoveAll(predicate)](#M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}- 'Gear.Components.SynchronizedObservableDictionary`2.RemoveAll(System.Func{`0,`1,System.Boolean})')
  - [RemoveAllAsync(predicate)](#M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}- 'Gear.Components.SynchronizedObservableDictionary`2.RemoveAllAsync(System.Func{`0,`1,System.Boolean})')
  - [RemoveAsync(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAsync-`0- 'Gear.Components.SynchronizedObservableDictionary`2.RemoveAsync(`0)')
  - [RemoveRange(keys)](#M-Gear-Components-SynchronizedObservableDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveRangeAsync(keys)](#M-Gear-Components-SynchronizedObservableDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableDictionary`2.RemoveRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRange(removeKeys,newKeyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRangeAsync(removeKeys,newKeyValuePairs)](#M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Reset()](#M-Gear-Components-SynchronizedObservableDictionary`2-Reset 'Gear.Components.SynchronizedObservableDictionary`2.Reset')
  - [Reset(dictionary)](#M-Gear-Components-SynchronizedObservableDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.Reset(System.Collections.Generic.IDictionary{`0,`1})')
  - [ResetAsync()](#M-Gear-Components-SynchronizedObservableDictionary`2-ResetAsync 'Gear.Components.SynchronizedObservableDictionary`2.ResetAsync')
  - [ResetAsync(dictionary)](#M-Gear-Components-SynchronizedObservableDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableDictionary`2.ResetAsync(System.Collections.Generic.IDictionary{`0,`1})')
  - [SetValue(key,value)](#M-Gear-Components-SynchronizedObservableDictionary`2-SetValue-System-Object,System-Object- 'Gear.Components.SynchronizedObservableDictionary`2.SetValue(System.Object,System.Object)')
  - [SetValueAsync(key,value)](#M-Gear-Components-SynchronizedObservableDictionary`2-SetValueAsync-`0,`1- 'Gear.Components.SynchronizedObservableDictionary`2.SetValueAsync(`0,`1)')
  - [TryGetValue(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-TryGetValue-`0- 'Gear.Components.SynchronizedObservableDictionary`2.TryGetValue(`0)')
  - [TryGetValueAsync(key)](#M-Gear-Components-SynchronizedObservableDictionary`2-TryGetValueAsync-`0- 'Gear.Components.SynchronizedObservableDictionary`2.TryGetValueAsync(`0)')
- [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')
  - [#ctor()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor')
  - [#ctor(comparer)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IComparer{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Collections.Generic.IComparer{`0})')
  - [#ctor(dictionary)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(dictionary,comparer)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IComparer{`0})')
  - [#ctor(synchronizationContext)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Threading.SynchronizationContext)')
  - [#ctor(synchronizationContext,comparer)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IComparer{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IComparer{`0})')
  - [#ctor(synchronizationContext,dictionary)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IDictionary{`0,`1})')
  - [#ctor(synchronizationContext,dictionary,comparer)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IDictionary{`0,`1},System.Collections.Generic.IComparer{`0})')
  - [Comparer](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-Comparer 'Gear.Components.SynchronizedObservableSortedDictionary`2.Comparer')
  - [ComparerAsync](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-ComparerAsync 'Gear.Components.SynchronizedObservableSortedDictionary`2.ComparerAsync')
  - [Count](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-Count 'Gear.Components.SynchronizedObservableSortedDictionary`2.Count')
  - [CountAsync](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-CountAsync 'Gear.Components.SynchronizedObservableSortedDictionary`2.CountAsync')
  - [DictionaryIsReadOnly](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-DictionaryIsReadOnly 'Gear.Components.SynchronizedObservableSortedDictionary`2.DictionaryIsReadOnly')
  - [GenericCollectionIsReadOnly](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-GenericCollectionIsReadOnly 'Gear.Components.SynchronizedObservableSortedDictionary`2.GenericCollectionIsReadOnly')
  - [IsCollectionSynchronized](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-IsCollectionSynchronized 'Gear.Components.SynchronizedObservableSortedDictionary`2.IsCollectionSynchronized')
  - [IsFixedSize](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-IsFixedSize 'Gear.Components.SynchronizedObservableSortedDictionary`2.IsFixedSize')
  - [Item](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-Item-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Item(`0)')
  - [Keys](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-Keys 'Gear.Components.SynchronizedObservableSortedDictionary`2.Keys')
  - [KeysCollection](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysCollection 'Gear.Components.SynchronizedObservableSortedDictionary`2.KeysCollection')
  - [KeysGenericCollection](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysGenericCollection 'Gear.Components.SynchronizedObservableSortedDictionary`2.KeysGenericCollection')
  - [KeysGenericEnumerable](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysGenericEnumerable 'Gear.Components.SynchronizedObservableSortedDictionary`2.KeysGenericEnumerable')
  - [SynchronizationContext](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-SynchronizationContext 'Gear.Components.SynchronizedObservableSortedDictionary`2.SynchronizationContext')
  - [SyncRoot](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-SyncRoot 'Gear.Components.SynchronizedObservableSortedDictionary`2.SyncRoot')
  - [Values](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-Values 'Gear.Components.SynchronizedObservableSortedDictionary`2.Values')
  - [ValuesCollection](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesCollection 'Gear.Components.SynchronizedObservableSortedDictionary`2.ValuesCollection')
  - [ValuesGenericCollection](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesGenericCollection 'Gear.Components.SynchronizedObservableSortedDictionary`2.ValuesGenericCollection')
  - [ValuesGenericEnumerable](#P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesGenericEnumerable 'Gear.Components.SynchronizedObservableSortedDictionary`2.ValuesGenericEnumerable')
  - [Add(key,value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-`0,`1- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Add(`0,`1)')
  - [Add(key,value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-System-Object,System-Object- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Add(System.Object,System.Object)')
  - [Add(item)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Add(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [AddAsync(key,value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddAsync-`0,`1- 'Gear.Components.SynchronizedObservableSortedDictionary`2.AddAsync(`0,`1)')
  - [AddRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.AddRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.AddRange(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.AddRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [AddRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.AddRangeAsync(System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Clear()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Clear 'Gear.Components.SynchronizedObservableSortedDictionary`2.Clear')
  - [ClearAsync()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ClearAsync 'Gear.Components.SynchronizedObservableSortedDictionary`2.ClearAsync')
  - [Contains(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Contains-System-Object- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Contains(System.Object)')
  - [Contains(item)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Contains(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [ContainsKey(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsKey-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ContainsKey(`0)')
  - [ContainsKeyAsync(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsKeyAsync-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ContainsKeyAsync(`0)')
  - [ContainsValue(value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsValue-`1- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ContainsValue(`1)')
  - [ContainsValueAsync(value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsValueAsync-`1- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ContainsValueAsync(`1)')
  - [CopyTo(array,index)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-CopyTo-System-Array,System-Int32- 'Gear.Components.SynchronizedObservableSortedDictionary`2.CopyTo(System.Array,System.Int32)')
  - [CopyTo(array,index)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32- 'Gear.Components.SynchronizedObservableSortedDictionary`2.CopyTo(System.Collections.Generic.KeyValuePair{`0,`1}[],System.Int32)')
  - [GetDictionaryEnumerator()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetDictionaryEnumerator 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetDictionaryEnumerator')
  - [GetEnumerator()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetEnumerator 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetEnumerator')
  - [GetKeyValuePairEnumerator()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetKeyValuePairEnumerator 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetKeyValuePairEnumerator')
  - [GetNonGenericEnumerator()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetNonGenericEnumerator 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetNonGenericEnumerator')
  - [GetRange(keys)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetRange(System.Collections.Generic.IEnumerable{`0})')
  - [GetRangeAsync(keys)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [GetValue(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetValue-System-Object- 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetValue(System.Object)')
  - [GetValueAsync(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetValueAsync-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.GetValueAsync(`0)')
  - [Remove(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Remove(`0)')
  - [Remove(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-System-Object- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Remove(System.Object)')
  - [Remove(item)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Remove(System.Collections.Generic.KeyValuePair{`0,`1})')
  - [RemoveAll(predicate)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.RemoveAll(System.Func{`0,`1,System.Boolean})')
  - [RemoveAllAsync(predicate)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.RemoveAllAsync(System.Func{`0,`1,System.Boolean})')
  - [RemoveAsync(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAsync-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.RemoveAsync(`0)')
  - [RemoveRange(keys)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveRangeAsync(keys)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.RemoveRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRange(removeKeys,newKeyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ReplaceRange(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRangeAsync(keyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [ReplaceRangeAsync(removeKeys,newKeyValuePairs)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ReplaceRangeAsync(System.Collections.Generic.IEnumerable{`0},System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}})')
  - [Reset()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Reset 'Gear.Components.SynchronizedObservableSortedDictionary`2.Reset')
  - [Reset(dictionary)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.Reset(System.Collections.Generic.IDictionary{`0,`1})')
  - [ResetAsync()](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ResetAsync 'Gear.Components.SynchronizedObservableSortedDictionary`2.ResetAsync')
  - [ResetAsync(dictionary)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}- 'Gear.Components.SynchronizedObservableSortedDictionary`2.ResetAsync(System.Collections.Generic.IDictionary{`0,`1})')
  - [SetValue(key,value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-SetValue-System-Object,System-Object- 'Gear.Components.SynchronizedObservableSortedDictionary`2.SetValue(System.Object,System.Object)')
  - [SetValueAsync(key,value)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-SetValueAsync-`0,`1- 'Gear.Components.SynchronizedObservableSortedDictionary`2.SetValueAsync(`0,`1)')
  - [TryGetValue(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-TryGetValue-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.TryGetValue(`0)')
  - [TryGetValueAsync(key)](#M-Gear-Components-SynchronizedObservableSortedDictionary`2-TryGetValueAsync-`0- 'Gear.Components.SynchronizedObservableSortedDictionary`2.TryGetValueAsync(`0)')
- [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')
  - [#ctor()](#M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor 'Gear.Components.SynchronizedRangeObservableCollection`1.#ctor')
  - [#ctor(collection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.#ctor(System.Collections.Generic.IEnumerable{`0})')
  - [#ctor(synchronizationContext)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Threading-SynchronizationContext- 'Gear.Components.SynchronizedRangeObservableCollection`1.#ctor(System.Threading.SynchronizationContext)')
  - [#ctor(synchronizationContext,collection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.#ctor(System.Threading.SynchronizationContext,System.Collections.Generic.IEnumerable{`0})')
  - [AddRange(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.AddRange(System.Collections.Generic.IEnumerable{`0})')
  - [AddRange(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRange-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.AddRange(System.Collections.Generic.IList{`0})')
  - [AddRangeAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.AddRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [AddRangeAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRangeAsync-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.AddRangeAsync(System.Collections.Generic.IList{`0})')
  - [GetAndRemoveAt(index)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-GetAndRemoveAt-System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.GetAndRemoveAt(System.Int32)')
  - [GetRange(index,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-GetRange-System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.GetRange(System.Int32,System.Int32)')
  - [GetRangeAsync(index,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-GetRangeAsync-System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.GetRangeAsync(System.Int32,System.Int32)')
  - [InsertRange(index,items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.InsertRange(System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [InsertRange(index,items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.InsertRange(System.Int32,System.Collections.Generic.IList{`0})')
  - [InsertRangeAsync(index,items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRangeAsync-System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.InsertRangeAsync(System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [InsertRangeAsync(index,items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRangeAsync-System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.InsertRangeAsync(System.Int32,System.Collections.Generic.IList{`0})')
  - [MoveRange(oldStartIndex,newStartIndex,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-MoveRange-System-Int32,System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.MoveRange(System.Int32,System.Int32,System.Int32)')
  - [MoveRangeAsync(oldStartIndex,newStartIndex,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-MoveRangeAsync-System-Int32,System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.MoveRangeAsync(System.Int32,System.Int32,System.Int32)')
  - [RemoveAll(predicate)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveAll-System-Func{`0,System-Boolean}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveAll(System.Func{`0,System.Boolean})')
  - [RemoveAllAsync(predicate)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveAllAsync-System-Func{`0,System-Boolean}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveAllAsync(System.Func{`0,System.Boolean})')
  - [RemoveRange(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRange(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveRange(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRange(System.Collections.Generic.IList{`0})')
  - [RemoveRange(index,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRange(System.Int32,System.Int32)')
  - [RemoveRangeAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRangeAsync(System.Collections.Generic.IEnumerable{`0})')
  - [RemoveRangeAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRangeAsync(System.Collections.Generic.IList{`0})')
  - [RemoveRangeAsync(index,count)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Int32,System-Int32- 'Gear.Components.SynchronizedRangeObservableCollection`1.RemoveRangeAsync(System.Int32,System.Int32)')
  - [ReplaceAll(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceAll(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceAll(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceAll(System.Collections.Generic.IList{`0})')
  - [ReplaceAllAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAllAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceAllAsync(System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceAllAsync(items)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAllAsync-System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceAllAsync(System.Collections.Generic.IList{`0})')
  - [ReplaceRange(index,count,collection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceRange(System.Int32,System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRange(index,count,list)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceRange(System.Int32,System.Int32,System.Collections.Generic.IList{`0})')
  - [ReplaceRangeAsync(index,count,collection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRangeAsync-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceRangeAsync(System.Int32,System.Int32,System.Collections.Generic.IEnumerable{`0})')
  - [ReplaceRangeAsync(index,count,list)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRangeAsync-System-Int32,System-Int32,System-Collections-Generic-IList{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ReplaceRangeAsync(System.Int32,System.Int32,System.Collections.Generic.IList{`0})')
  - [Reset(newCollection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-Reset-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.Reset(System.Collections.Generic.IEnumerable{`0})')
  - [ResetAsync(newCollection)](#M-Gear-Components-SynchronizedRangeObservableCollection`1-ResetAsync-System-Collections-Generic-IEnumerable{`0}- 'Gear.Components.SynchronizedRangeObservableCollection`1.ResetAsync(System.Collections.Generic.IEnumerable{`0})')
- [TaskResolver](#T-Gear-Components-TaskResolver 'Gear.Components.TaskResolver')
  - [ResolveAsync(potentialTask)](#M-Gear-Components-TaskResolver-ResolveAsync-System-Object- 'Gear.Components.TaskResolver.ResolveAsync(System.Object)')
- [WeakEventHandler](#T-Gear-Components-WeakEventHandler 'Gear.Components.WeakEventHandler')
  - [#ctor(sender)](#M-Gear-Components-WeakEventHandler-#ctor-System-Object- 'Gear.Components.WeakEventHandler.#ctor(System.Object)')
  - [Clear()](#M-Gear-Components-WeakEventHandler-Clear 'Gear.Components.WeakEventHandler.Clear')
  - [Raise(e)](#M-Gear-Components-WeakEventHandler-Raise-System-EventArgs- 'Gear.Components.WeakEventHandler.Raise(System.EventArgs)')
  - [Subscribe(eventHandler)](#M-Gear-Components-WeakEventHandler-Subscribe-System-EventHandler- 'Gear.Components.WeakEventHandler.Subscribe(System.EventHandler)')
  - [Unsubscribe(eventHandler)](#M-Gear-Components-WeakEventHandler-Unsubscribe-System-EventHandler- 'Gear.Components.WeakEventHandler.Unsubscribe(System.EventHandler)')
- [WeakEventHandler\`1](#T-Gear-Components-WeakEventHandler`1 'Gear.Components.WeakEventHandler`1')
  - [#ctor(sender)](#M-Gear-Components-WeakEventHandler`1-#ctor-System-Object- 'Gear.Components.WeakEventHandler`1.#ctor(System.Object)')
  - [Clear()](#M-Gear-Components-WeakEventHandler`1-Clear 'Gear.Components.WeakEventHandler`1.Clear')
  - [Raise(e)](#M-Gear-Components-WeakEventHandler`1-Raise-`0- 'Gear.Components.WeakEventHandler`1.Raise(`0)')
  - [Subscribe(eventHandler)](#M-Gear-Components-WeakEventHandler`1-Subscribe-System-EventHandler{`0}- 'Gear.Components.WeakEventHandler`1.Subscribe(System.EventHandler{`0})')
  - [Unsubscribe(eventHandler)](#M-Gear-Components-WeakEventHandler`1-Unsubscribe-System-EventHandler{`0}- 'Gear.Components.WeakEventHandler`1.Unsubscribe(System.EventHandler{`0})')

<a name='T-Gear-Components-AsyncDisposable'></a>
## AsyncDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources asynchronously

<a name='P-Gear-Components-AsyncDisposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-AsyncDisposable-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-AsyncDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-AsyncDisposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-AsyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-AsyncDisposable-Disposed 'Gear.Components.AsyncDisposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-AsyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-AsyncDisposable-Disposing 'Gear.Components.AsyncDisposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-AsyncDisposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='M-Gear-Components-AsyncDisposable-UsingAsync-Gear-Components-IAsyncDisposable,System-Action,System-Threading-CancellationToken-'></a>
### UsingAsync(asyncDisposable,action,cancellationToken) `method`

##### Summary

Executes an action and then asynchronously disposes of an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| asyncDisposable | [Gear.Components.IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable') | The object to be disposed |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The action to execute |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token used to cancel the disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `action`is null |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-AsyncDisposable-UsingAsync-Gear-Components-IAsyncDisposable,System-Func{System-Threading-Tasks-Task},System-Threading-CancellationToken-'></a>
### UsingAsync(asyncDisposable,asyncAction,cancellationToken) `method`

##### Summary

Executes an action and then asynchronously disposes of an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| asyncDisposable | [Gear.Components.IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable') | The object to be disposed |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The action to execute |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token used to cancel the disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `asyncAction`is null |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | disposal was interrupted by a cancellation request |

<a name='T-Gear-Components-AsyncDisposableExtensions'></a>
## AsyncDisposableExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for dealing with instances of [IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable')

<a name='M-Gear-Components-AsyncDisposableExtensions-UsingAsync-Gear-Components-IAsyncDisposable,System-Action,System-Threading-CancellationToken-'></a>
### UsingAsync(asyncDisposable,action,cancellationToken) `method`

##### Summary

Executes an action and then asynchronously disposes of an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| asyncDisposable | [Gear.Components.IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable') | The object to be disposed |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The action to execute |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token used to cancel the disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `action`is null |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-AsyncDisposableExtensions-UsingAsync-Gear-Components-IAsyncDisposable,System-Func{System-Threading-Tasks-Task},System-Threading-CancellationToken-'></a>
### UsingAsync(asyncDisposable,asyncAction,cancellationToken) `method`

##### Summary

Executes an action and then asynchronously disposes of an object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| asyncDisposable | [Gear.Components.IAsyncDisposable](#T-Gear-Components-IAsyncDisposable 'Gear.Components.IAsyncDisposable') | The object to be disposed |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The action to execute |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token used to cancel the disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `asyncAction`is null |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | disposal was interrupted by a cancellation request |

<a name='T-Gear-Components-AsyncDisposablePropertyChangeNotifier'></a>
## AsyncDisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources asynchronously and notifying about property changes

<a name='P-Gear-Components-AsyncDisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-AsyncDisposablePropertyChangeNotifier-Disposed 'Gear.Components.AsyncDisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-AsyncDisposablePropertyChangeNotifier-Disposing 'Gear.Components.AsyncDisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-AsyncDisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-AsyncExtensions'></a>
## AsyncExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for dealing with async utilities like [TaskCompletionSource\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1 'System.Threading.Tasks.TaskCompletionSource`1')

<a name='M-Gear-Components-AsyncExtensions-AttemptSetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Action-'></a>
### AttemptSetResult\`\`1(taskCompletionSource,action) `method`

##### Summary

Invokes a void method and then [SetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetResult 'System.Threading.Tasks.TaskCompletionSource`1.SetResult(`0)')with the default value of `TResult`if it succeeds; otherwise invokes [SetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetException 'System.Threading.Tasks.TaskCompletionSource`1.SetException(System.Exception)')with the exception thrown by the method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The void method to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptSetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{``0}-'></a>
### AttemptSetResult\`\`1(taskCompletionSource,func) `method`

##### Summary

Invokes a method with a return value and then [SetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetResult 'System.Threading.Tasks.TaskCompletionSource`1.SetResult(`0)')with what it returned; otherwise invokes [SetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetException 'System.Threading.Tasks.TaskCompletionSource`1.SetException(System.Exception)')with the exception thrown by the method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The method with a return value to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptSetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task}-'></a>
### AttemptSetResultAsync\`\`1(taskCompletionSource,asyncAction) `method`

##### Summary

Invokes a void async method and then [SetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetResult 'System.Threading.Tasks.TaskCompletionSource`1.SetResult(`0)')with the default value of `TResult`if it succeeds; otherwise invokes [SetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetException 'System.Threading.Tasks.TaskCompletionSource`1.SetException(System.Exception)')with the exception thrown by the method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The void async method to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptSetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task{``0}}-'></a>
### AttemptSetResultAsync\`\`1(taskCompletionSource,asyncFunc) `method`

##### Summary

Invokes an async method with a return value and then [SetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetResult 'System.Threading.Tasks.TaskCompletionSource`1.SetResult(`0)')with what it returned; otherwise invokes [SetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.SetException 'System.Threading.Tasks.TaskCompletionSource`1.SetException(System.Exception)')with the exception thrown by the method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| asyncFunc | [System.Func{System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task{``0}}') | The async method with a return value to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptTrySetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Action-'></a>
### AttemptTrySetResult\`\`1(taskCompletionSource,action) `method`

##### Summary

Invokes a void method and then [TrySetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetResult 'System.Threading.Tasks.TaskCompletionSource`1.TrySetResult(`0)')with the default value of `TResult`if it succeeds, returning the result; otherwise invokes [TrySetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetException 'System.Threading.Tasks.TaskCompletionSource`1.TrySetException(System.Exception)')with the exception thrown by the method, returning the result

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The void method to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptTrySetResult``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{``0}-'></a>
### AttemptTrySetResult\`\`1(taskCompletionSource,func) `method`

##### Summary

Invokes a method with a return value and then [TrySetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetResult 'System.Threading.Tasks.TaskCompletionSource`1.TrySetResult(`0)')with what it returned, returning the result; otherwise invokes [TrySetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetException 'System.Threading.Tasks.TaskCompletionSource`1.TrySetException(System.Exception)')with the exception thrown by the method, returning the result

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The method with a return value to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptTrySetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task}-'></a>
### AttemptTrySetResultAsync\`\`1(taskCompletionSource,asyncAction) `method`

##### Summary

Invokes a void async method and then [TrySetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetResult 'System.Threading.Tasks.TaskCompletionSource`1.TrySetResult(`0)')with the default value of `TResult`if it succeeds, returning the result; otherwise invokes [TrySetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetException 'System.Threading.Tasks.TaskCompletionSource`1.TrySetException(System.Exception)')with the exception thrown by the method, returning the result

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The void async method to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='M-Gear-Components-AsyncExtensions-AttemptTrySetResultAsync``1-System-Threading-Tasks-TaskCompletionSource{``0},System-Func{System-Threading-Tasks-Task{``0}}-'></a>
### AttemptTrySetResultAsync\`\`1(taskCompletionSource,asyncFunc) `method`

##### Summary

Invokes an async method with a return value and then [TrySetResult](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetResult 'System.Threading.Tasks.TaskCompletionSource`1.TrySetResult(`0)')with what it returned, returning the result; otherwise invokes [TrySetException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource`1.TrySetException 'System.Threading.Tasks.TaskCompletionSource`1.TrySetException(System.Exception)')with the exception thrown by the method, returning the result

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| taskCompletionSource | [System.Threading.Tasks.TaskCompletionSource{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.TaskCompletionSource 'System.Threading.Tasks.TaskCompletionSource{``0}') | The task completion source |
| asyncFunc | [System.Func{System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task{``0}}') | The async method with a return value to invoke |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The generic type argument of the task completion source |

<a name='T-Gear-Components-AsyncSynchronizationContext'></a>
## AsyncSynchronizationContext `type`

##### Namespace

Gear.Components

##### Summary

Provides a synchronization context for the Task Parallel Library

<a name='M-Gear-Components-AsyncSynchronizationContext-Post-System-Threading-SendOrPostCallback,System-Object-'></a>
### Post(d,state) `method`

##### Summary

Dispatches an asynchronous message to the synchronization context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| d | [System.Threading.SendOrPostCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SendOrPostCallback 'System.Threading.SendOrPostCallback') | The [SendOrPostCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SendOrPostCallback 'System.Threading.SendOrPostCallback')delegate to call |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object passed to the delegate |

<a name='M-Gear-Components-AsyncSynchronizationContext-Send-System-Threading-SendOrPostCallback,System-Object-'></a>
### Send(d,state) `method`

##### Summary

Dispatches a synchronous message to the synchronization context

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| d | [System.Threading.SendOrPostCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SendOrPostCallback 'System.Threading.SendOrPostCallback') | The [SendOrPostCallback](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SendOrPostCallback 'System.Threading.SendOrPostCallback')delegate to call |
| state | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object passed to the delegate |

<a name='T-Gear-Components-ChangeNotificationExtensions'></a>
## ChangeNotificationExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for managing event handlers for instances of [INotifyCollectionChanged](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.INotifyCollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged'), [INotifyDictionaryChanged\`2](#T-Gear-Components-INotifyDictionaryChanged`2 'Gear.Components.INotifyDictionaryChanged`2'), [INotifyGenericCollectionChanged\`1](#T-Gear-Components-INotifyGenericCollectionChanged`1 'Gear.Components.INotifyGenericCollectionChanged`1'), [INotifyPropertyChanged](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.INotifyPropertyChanged 'System.ComponentModel.INotifyPropertyChanged'), and [INotifyPropertyChanging](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.INotifyPropertyChanging 'System.ComponentModel.INotifyPropertyChanging')

<a name='M-Gear-Components-ChangeNotificationExtensions-OnCollectionChanged-System-Collections-Specialized-INotifyCollectionChanged,System-Action{System-Collections-Specialized-NotifyCollectionChangedEventArgs}-'></a>
### OnCollectionChanged(notifyingCollection,onCollectionChanged) `method`

##### Summary

Subscribes to the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event using the specified handler

##### Returns

An action that will unsubscribe the handler from the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| notifyingCollection | [System.Collections.Specialized.INotifyCollectionChanged](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.INotifyCollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged') | The notifying collection |
| onCollectionChanged | [System.Action{System.Collections.Specialized.NotifyCollectionChangedEventArgs}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{System.Collections.Specialized.NotifyCollectionChangedEventArgs}') | The handler |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnDictionaryChanged``2-Gear-Components-INotifyDictionaryChanged{``0,``1},System-Action{Gear-Components-NotifyDictionaryChangedEventArgs{``0,``1}}-'></a>
### OnDictionaryChanged\`\`2(notifyingDictionary,onDictionaryChanged) `method`

##### Summary

Subscribes to the [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event using the specified handler

##### Returns

An action that will unsubscribe the handler from the [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| notifyingDictionary | [Gear.Components.INotifyDictionaryChanged{\`\`0,\`\`1}](#T-Gear-Components-INotifyDictionaryChanged{``0,``1} 'Gear.Components.INotifyDictionaryChanged{``0,``1}') | The notifying dictionary |
| onDictionaryChanged | [System.Action{Gear.Components.NotifyDictionaryChangedEventArgs{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{Gear.Components.NotifyDictionaryChangedEventArgs{``0,``1}}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnGenericCollectionChanged``1-Gear-Components-INotifyGenericCollectionChanged{``0},System-Action{Gear-Components-INotifyGenericCollectionChangedEventArgs{``0}}-'></a>
### OnGenericCollectionChanged\`\`1(notifyingCollection,onGenericCollectionChanged) `method`

##### Summary

Subscribes to the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event using the specified handler

##### Returns

An action that will unsubscribe the handler from the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| notifyingCollection | [Gear.Components.INotifyGenericCollectionChanged{\`\`0}](#T-Gear-Components-INotifyGenericCollectionChanged{``0} 'Gear.Components.INotifyGenericCollectionChanged{``0}') | The notifying collection |
| onGenericCollectionChanged | [System.Action{Gear.Components.INotifyGenericCollectionChangedEventArgs{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{Gear.Components.INotifyGenericCollectionChangedEventArgs{``0}}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the items in the collection |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChange``2-``0,System-String,System-Action{``1},System-Action{``1}-'></a>
### OnPropertyChange\`\`2(obj,propertyName,onPropertyChanging,onPropertyChanged) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')and [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')events and executes the specified handlers when the specified property is changing or has changed

##### Returns

An action that will unsubscribe the handlers from the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')and [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')events

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property |
| onPropertyChanging | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler to execute when the property is changing |
| onPropertyChanged | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler to execute when the property has changed |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChange``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1},System-Action{``1}-'></a>
### OnPropertyChange\`\`2(obj,propertyExpression,onPropertyChanging,onPropertyChanged) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event and executes the specified handlers when the specified property is changing or has changed

##### Returns

An action that will unsubscribe the handlers from the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')and [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')events

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyExpression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | An expression indicating the property |
| onPropertyChanging | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler to execute when the property is changing |
| onPropertyChanged | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler to execute when the property has changed |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanged``2-``0,System-String,System-Action{``1}-'></a>
### OnPropertyChanged\`\`2(obj,propertyName,onPropertyChanged) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event and executes the specified handler when the specified property has changed

##### Returns

An action that will unsubscribe the handler from the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property |
| onPropertyChanged | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanged``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1}-'></a>
### OnPropertyChanged\`\`2(obj,propertyExpression,onPropertyChanged) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event and executes the specified handler when the specified property has changed

##### Returns

An action that will unsubscribe the handler from the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyExpression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | An expression indicating the property |
| onPropertyChanged | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanging``2-``0,System-String,System-Action{``1}-'></a>
### OnPropertyChanging\`\`2(obj,propertyName,onPropertyChanging) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event and executes the specified handler when the specified property is changing

##### Returns

An action that will unsubscribe the handler from the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property |
| onPropertyChanging | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='M-Gear-Components-ChangeNotificationExtensions-OnPropertyChanging``2-``0,System-Linq-Expressions-Expression{System-Func{``0,``1}},System-Action{``1}-'></a>
### OnPropertyChanging\`\`2(obj,propertyExpression,onPropertyChanging) `method`

##### Summary

Subscribes to the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event and executes the specified handler when the specified property is changing

##### Returns

An action that will unsubscribe the handler from the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [\`\`0](#T-``0 '``0') | The notifying object |
| propertyExpression | [System.Linq.Expressions.Expression{System.Func{\`\`0,\`\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Linq.Expressions.Expression 'System.Linq.Expressions.Expression{System.Func{``0,``1}}') | An expression indicating the property |
| onPropertyChanging | [System.Action{\`\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action{``1}') | The handler |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TInstance | The type of the notifying object |
| TPropertyValue | The type of the property |

<a name='T-Gear-Components-Disposable'></a>
## Disposable `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources asynchronously or synchronously

<a name='P-Gear-Components-Disposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-Disposable-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-Disposable-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-Disposable-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-Disposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-Disposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-Disposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-Disposable-Disposed 'Gear.Components.Disposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-Disposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-Disposable-Disposing 'Gear.Components.Disposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-Disposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-DisposablePropertyChangeNotifier'></a>
## DisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources asynchronously or synchronously and notifying about property changes

<a name='P-Gear-Components-DisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-DisposablePropertyChangeNotifier-Disposed 'Gear.Components.DisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-DisposablePropertyChangeNotifier-Disposing 'Gear.Components.DisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-DisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-DisposalNotificationEventArgs'></a>
## DisposalNotificationEventArgs `type`

##### Namespace

Gear.Components

##### Summary

Represents the arguments for the [](#E-Gear-Components-INotifyDisposalOverridden-DisposalOverridden 'Gear.Components.INotifyDisposalOverridden.DisposalOverridden'), [](#E-Gear-Components-INotifyDisposed-Disposed 'Gear.Components.INotifyDisposed.Disposed'), and [](#E-Gear-Components-INotifyDisposing-Disposing 'Gear.Components.INotifyDisposing.Disposing')events

<a name='M-Gear-Components-DisposalNotificationEventArgs-#ctor-System-Boolean-'></a>
### #ctor(isFinalizer) `constructor`

##### Summary

Initializes a new instance of the [DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs')class

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| isFinalizer | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | `true`if the object is being disposed by the finalizer; otherwise, `false` |

<a name='P-Gear-Components-DisposalNotificationEventArgs-IsFinalizer'></a>
### IsFinalizer `property`

##### Summary

Gets whether the object is being disposed by the finalizer

<a name='T-Gear-Components-EnumerableExtensions'></a>
## EnumerableExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for dealing with [IEnumerable](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IEnumerable 'System.Collections.IEnumerable')and [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1')

<a name='M-Gear-Components-EnumerableExtensions-FindIndex``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}-'></a>
### FindIndex\`\`1(source,predicate) `method`

##### Summary

Finds the index of the first element in the source that satisfies the specified predicate

##### Returns

The index of the first element that satisfies the predicate; or, `-1`if none did

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| predicate | [System.Predicate{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Predicate 'System.Predicate{``0}') | The predicate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-FindIndicies``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}-'></a>
### FindIndicies\`\`1(source,predicate) `method`

##### Summary

Finds the indicies of the elements in the source that satisfy the specified predicate

##### Returns

The indicies of the elements that satisfy the predicate

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| predicate | [System.Predicate{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Predicate 'System.Predicate{``0}') | The predicate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-FindLastIndex``1-System-Collections-Generic-IEnumerable{``0},System-Predicate{``0}-'></a>
### FindLastIndex\`\`1(source,predicate) `method`

##### Summary

Finds the index of the last element in the source that satisfies the specified predicate

##### Returns

The index of the last element that satisfies the predicate; or, `-1`if none did

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| predicate | [System.Predicate{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Predicate 'System.Predicate{``0}') | The predicate |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-IndexOf``1-System-Collections-Generic-IEnumerable{``0},``0-'></a>
### IndexOf\`\`1(source,item) `method`

##### Summary

Finds the first index of the specified item in the source

##### Returns

The first index of the item; or, `-1`if it was not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| item | [\`\`0](#T-``0 '``0') | The item |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-IndiciesOf``1-System-Collections-Generic-IEnumerable{``0},``0-'></a>
### IndiciesOf\`\`1(source,item) `method`

##### Summary

Finds the indicies of the specified item in the source

##### Returns

The indicies of the item

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| item | [\`\`0](#T-``0 '``0') | The item |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-LastIndexOf``1-System-Collections-Generic-IEnumerable{``0},``0-'></a>
### LastIndexOf\`\`1(source,item) `method`

##### Summary

Finds the last index of the specified item in the source

##### Returns

The last index of the item; or, `-1`if it was not found

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The source |
| item | [\`\`0](#T-``0 '``0') | The item |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TSource | The type of the elements in the source |

<a name='M-Gear-Components-EnumerableExtensions-Repeat``1-``0,System-Int32-'></a>
### Repeat\`\`1(item,count) `method`

##### Summary

Creates an [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1')that contains a specified number of instances of the item

##### Returns

The [IEnumerable\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable`1 'System.Collections.Generic.IEnumerable`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [\`\`0](#T-``0 '``0') | The item |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of instances |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the item |

<a name='T-Gear-Components-EquatableList`1'></a>
## EquatableList\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents a strongly typed list of objects that can be compared to other lists

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the elements in the list |

<a name='M-Gear-Components-EquatableList`1-#ctor-System-Collections-Generic-IReadOnlyList{`0}-'></a>
### #ctor(elements) `constructor`

##### Summary

Initializes a new instance of the [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')class that contains elements copied from the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| elements | [System.Collections.Generic.IReadOnlyList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{`0}') | The collection whose elements are copied |

<a name='P-Gear-Components-EquatableList`1-Count'></a>
### Count `property`

##### Summary

Gets the number of elements contained in the [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')

<a name='P-Gear-Components-EquatableList`1-Item-System-Int32-'></a>
### Item `property`

##### Summary

Gets the element at the specified index

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to get |

<a name='M-Gear-Components-EquatableList`1-Equals-System-Object-'></a>
### Equals(obj) `method`

##### Summary

Determines whether the specified object is equal to the current object

##### Returns

`true`if the specified object is equal to the current object; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to compare with the current object |

<a name='M-Gear-Components-EquatableList`1-Equals-Gear-Components-EquatableList{`0}-'></a>
### Equals(other) `method`

##### Summary

Determines whether the specified [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')is equal to the current [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')

##### Returns

`true`if the specified [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')is equal to the current [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| other | [Gear.Components.EquatableList{\`0}](#T-Gear-Components-EquatableList{`0} 'Gear.Components.EquatableList{`0}') | The [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')to compare with the current [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1') |

<a name='M-Gear-Components-EquatableList`1-GetEnumerator'></a>
### GetEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')

##### Returns



##### Parameters

This method has no parameters.

<a name='M-Gear-Components-EquatableList`1-GetHashCode'></a>
### GetHashCode() `method`

##### Summary

Gets a hash code for the [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')

##### Returns

A hash code for the [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-EquatableList`1-op_Equality-Gear-Components-EquatableList{`0},Gear-Components-EquatableList{`0}-'></a>
### op_Equality(a,b) `method`

##### Summary

Determines whether two specified instances of [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')are equal

##### Returns

`true`if `a`and `b`represent the list; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Gear.Components.EquatableList{\`0}](#T-Gear-Components-EquatableList{`0} 'Gear.Components.EquatableList{`0}') | The first object to compare |
| b | [Gear.Components.EquatableList{\`0}](#T-Gear-Components-EquatableList{`0} 'Gear.Components.EquatableList{`0}') | The second object to compare |

<a name='M-Gear-Components-EquatableList`1-op_Inequality-Gear-Components-EquatableList{`0},Gear-Components-EquatableList{`0}-'></a>
### op_Inequality(a,b) `method`

##### Summary

Determines whether two specified instances of [EquatableList\`1](#T-Gear-Components-EquatableList`1 'Gear.Components.EquatableList`1')are not equal

##### Returns

`true`if `a`and `b`do not represent the list; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [Gear.Components.EquatableList{\`0}](#T-Gear-Components-EquatableList{`0} 'Gear.Components.EquatableList{`0}') | The first object to compare |
| b | [Gear.Components.EquatableList{\`0}](#T-Gear-Components-EquatableList{`0} 'Gear.Components.EquatableList{`0}') | The second object to compare |

<a name='T-Gear-Components-ExceptionExtensions'></a>
## ExceptionExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for dealing with exceptions

<a name='M-Gear-Components-ExceptionExtensions-GetFullDetails-System-Exception-'></a>
### GetFullDetails(ex) `method`

##### Summary

Creates an indented textual representation of an exception and all of its inner exceptions, including exception types, messages, and stack traces, and traversing multiple inner exceptions in the case of [AggregateException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.AggregateException 'System.AggregateException')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| ex | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The exception for which to generate the textual representation |

<a name='T-Gear-Components-ExcludeFromCodeCoverageAttribute'></a>
## ExcludeFromCodeCoverageAttribute `type`

##### Namespace

Gear.Components

##### Summary

Specifies that the attributed code should be excluded from code coverage information

<a name='T-Gear-Components-FastComparer'></a>
## FastComparer `type`

##### Namespace

Gear.Components

##### Summary

Provides a method for comparing instances of a type that is not known at compile time

<a name='P-Gear-Components-FastComparer-Type'></a>
### Type `property`

##### Summary

Gets the type for which this [FastComparer](#T-Gear-Components-FastComparer 'Gear.Components.FastComparer')makes comparisons

<a name='M-Gear-Components-FastComparer-Compare-System-Object,System-Object-'></a>
### Compare(x,y) `method`

##### Summary

Performs a case-sensitive comparison of two objects of the type indicated by [Type](#P-Gear-Components-FastComparer-Type 'Gear.Components.FastComparer.Type')and returns a value indicating whether one is less than, equal to, or greater than the other

##### Returns

A signed integer that indicates the relative values of `x`and `y`, as shown in the following table:

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The first object to compare |
| y | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The second object to compare |

<a name='M-Gear-Components-FastComparer-Create-System-Type-'></a>
### Create(type) `method`

##### Summary

Gets a [FastComparer](#T-Gear-Components-FastComparer 'Gear.Components.FastComparer')for the specified type

##### Returns

A [FastComparer](#T-Gear-Components-FastComparer 'Gear.Components.FastComparer')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type |

<a name='T-Gear-Components-FastDefault'></a>
## FastDefault `type`

##### Namespace

Gear.Components

##### Summary

Provides a method for getting the default value of a type that is not known at compile time

<a name='M-Gear-Components-FastDefault-Get-System-Type-'></a>
### Get(type) `method`

##### Summary

Gets the default value for the specified type

##### Returns

The default value

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type |

<a name='T-Gear-Components-FastEqualityComparer'></a>
## FastEqualityComparer `type`

##### Namespace

Gear.Components

##### Summary

Provides methods for testing equality of and getting hash codes for instances of a type that is not known at compile time

<a name='P-Gear-Components-FastEqualityComparer-Type'></a>
### Type `property`

##### Summary

Gets the type for which this [FastEqualityComparer](#T-Gear-Components-FastEqualityComparer 'Gear.Components.FastEqualityComparer')tests equality and gets hash codes

<a name='M-Gear-Components-FastEqualityComparer-Create-System-Type-'></a>
### Create(type) `method`

##### Summary

Gets a [FastEqualityComparer](#T-Gear-Components-FastEqualityComparer 'Gear.Components.FastEqualityComparer')for the specified type

##### Returns

A [FastEqualityComparer](#T-Gear-Components-FastEqualityComparer 'Gear.Components.FastEqualityComparer')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| type | [System.Type](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Type 'System.Type') | The type |

<a name='M-Gear-Components-FastEqualityComparer-Equals-System-Object,System-Object-'></a>
### Equals(x,y) `method`

##### Summary

Determines whether the specified objects of the type indicated by [Type](#P-Gear-Components-FastEqualityComparer-Type 'Gear.Components.FastEqualityComparer.Type')are equal

##### Returns

`true`if the specified objects are equal; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| x | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The first object to compare |
| y | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The second object to compare |

<a name='M-Gear-Components-FastEqualityComparer-GetHashCode-System-Object-'></a>
### GetHashCode(obj) `method`

##### Summary

Returns a hash code for the specified object of the type indicated by [Type](#P-Gear-Components-FastEqualityComparer-Type 'Gear.Components.FastEqualityComparer.Type')

##### Returns

A hash code for the specified object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| obj | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The obect for which a hash code is to be returned |

<a name='T-Gear-Components-FastMethodInfo'></a>
## FastMethodInfo `type`

##### Namespace

Gear.Components

##### Summary

Provides a method for invoking a method that is not known at compile time

<a name='M-Gear-Components-FastMethodInfo-#ctor-System-Reflection-MethodInfo-'></a>
### #ctor(methodInfo) `constructor`

##### Summary

Initializes a new instance of the [FastMethodInfo](#T-Gear-Components-FastMethodInfo 'Gear.Components.FastMethodInfo')class based on the specified [MethodInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MethodInfo 'System.Reflection.MethodInfo')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| methodInfo | [System.Reflection.MethodInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MethodInfo 'System.Reflection.MethodInfo') | The [MethodInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MethodInfo 'System.Reflection.MethodInfo')reflecting the method to be invoked |

<a name='P-Gear-Components-FastMethodInfo-MethodInfo'></a>
### MethodInfo `property`

##### Summary

Gets the [MethodInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Reflection.MethodInfo 'System.Reflection.MethodInfo')reflecting the method this [FastMethodInfo](#T-Gear-Components-FastMethodInfo 'Gear.Components.FastMethodInfo')will invoke

<a name='M-Gear-Components-FastMethodInfo-Invoke-System-Object,System-Object[]-'></a>
### Invoke(instance,arguments) `method`

##### Summary

Invokes the method reflected by [MethodInfo](#P-Gear-Components-FastMethodInfo-MethodInfo 'Gear.Components.FastMethodInfo.MethodInfo')

##### Returns

An object containing the return value of the invoked method

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| instance | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object on which to invoke the method (if a method is static, this argument is ignored) |
| arguments | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | An argument list for the invoked method |

<a name='T-Gear-Components-GenericOperations'></a>
## GenericOperations `type`

##### Namespace

Gear.Components

##### Summary

Provides methods for adding, dividing, multiplying, and/or subtracting objects

<a name='M-Gear-Components-GenericOperations-Add``1-``0,``0-'></a>
### Add\`\`1(a,b) `method`

##### Summary

Adds the values of two specified `T`objects

##### Returns

The sum of `a`and `b`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`\`0](#T-``0 '``0') | The first value to add |
| b | [\`\`0](#T-``0 '``0') | The second value to add |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the objects for which addition is being performed |

<a name='M-Gear-Components-GenericOperations-Divide``1-``0,``0-'></a>
### Divide\`\`1(a,b) `method`

##### Summary

Divides a specified `T`value by another specified `T`value

##### Returns

The result of the division

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`\`0](#T-``0 '``0') | The value to be divided |
| b | [\`\`0](#T-``0 '``0') | The value to divide by |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the objects for which division is being performed |

<a name='M-Gear-Components-GenericOperations-Multiply``1-``0,``0-'></a>
### Multiply\`\`1(a,b) `method`

##### Summary

Multiplies two specified `T`values

##### Returns

The product of `a`and `b`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`\`0](#T-``0 '``0') | The first value to multiply |
| b | [\`\`0](#T-``0 '``0') | The second value to multiply |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the objects for which multiplication is being performed |

<a name='M-Gear-Components-GenericOperations-Subtract``1-``0,``0-'></a>
### Subtract\`\`1(a,b) `method`

##### Summary

Subtracts a `T`value from another `T`value

##### Returns

The result of subtracting `b`from `a`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`\`0](#T-``0 '``0') | The value to subtract from (the minuend) |
| b | [\`\`0](#T-``0 '``0') | he value to subtract (the subtrahend) |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the objects for which subtraction is being performed |

<a name='T-Gear-Components-GenericOperations`1'></a>
## GenericOperations\`1 `type`

##### Namespace

Gear.Components

##### Summary

Provides methods for adding, dividing, multiplying, and/or subtracting instances of `T`

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of objects for which operations are provided |

<a name='M-Gear-Components-GenericOperations`1-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [GenericOperations\`1](#T-Gear-Components-GenericOperations`1 'Gear.Components.GenericOperations`1')class

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-GenericOperations`1-Add-`0,`0-'></a>
### Add(a,b) `method`

##### Summary

Adds the values of two specified `T`objects

##### Returns

The sum of `a`and `b`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`0](#T-`0 '`0') | The first value to add |
| b | [\`0](#T-`0 '`0') | The second value to add |

<a name='M-Gear-Components-GenericOperations`1-Divide-`0,`0-'></a>
### Divide(a,b) `method`

##### Summary

Divides a specified `T`value by another specified `T`value

##### Returns

The result of the division

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`0](#T-`0 '`0') | The value to be divided |
| b | [\`0](#T-`0 '`0') | The value to divide by |

<a name='M-Gear-Components-GenericOperations`1-Multiply-`0,`0-'></a>
### Multiply(a,b) `method`

##### Summary

Multiplies two specified `T`values

##### Returns

The product of `a`and `b`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`0](#T-`0 '`0') | The first value to multiply |
| b | [\`0](#T-`0 '`0') | The second value to multiply |

<a name='M-Gear-Components-GenericOperations`1-Subtract-`0,`0-'></a>
### Subtract(a,b) `method`

##### Summary

Subtracts a `T`value from another `T`value

##### Returns

The result of subtracting `b`from `a`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| a | [\`0](#T-`0 '`0') | The value to subtract from (the minuend) |
| b | [\`0](#T-`0 '`0') | he value to subtract (the subtrahend) |

<a name='T-Gear-Components-HashCodes'></a>
## HashCodes `type`

##### Namespace

Gear.Components

##### Summary

Provides utlities for generating hash codes to be returned from overrides of [GetHashCode](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object.GetHashCode 'System.Object.GetHashCode')

<a name='M-Gear-Components-HashCodes-CombineElements``1-System-Collections-Generic-IEnumerable{``0}-'></a>
### CombineElements\`\`1(source) `method`

##### Summary

Gets the hash codes for multiple elements in a sequence and produces a single combined hash code

##### Returns

The combined hash code

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| source | [System.Collections.Generic.IEnumerable{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{``0}') | The sequence of elements |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the sequence |

<a name='M-Gear-Components-HashCodes-CombineHashCodes-System-Int32[]-'></a>
### CombineHashCodes(hashCodes) `method`

##### Summary

Combines multiple hash codes into a single hash code

##### Returns

The combined hash code

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| hashCodes | [System.Int32[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32[] 'System.Int32[]') | The hash codes to combine |

<a name='M-Gear-Components-HashCodes-CombineObjects-System-Object[]-'></a>
### CombineObjects(objects) `method`

##### Summary

Gets the hash codes for multiple objects and produces a single combined hash code

##### Returns

The combined hash code

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| objects | [System.Object[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object[] 'System.Object[]') | The objects for which to get hash codes |

<a name='T-Gear-Components-IAsyncDisposable'></a>
## IAsyncDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides an asynchronous mechanism for releasing unmanaged resources

<a name='M-Gear-Components-IAsyncDisposable-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | The cancellation token used to cancel the disposal |

<a name='T-Gear-Components-IDisposeStatus'></a>
## IDisposeStatus `type`

##### Namespace

Gear.Components

##### Summary

Provides the disposal status of an object

<a name='P-Gear-Components-IDisposeStatus-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='T-Gear-Components-INotifyDictionaryChanged'></a>
## INotifyDictionaryChanged `type`

##### Namespace

Gear.Components

##### Summary

Notifies listeners of dynamic changes, such as when a value is added and removed or the whole dictionary is cleared

<a name='T-Gear-Components-INotifyDictionaryChanged`2'></a>
## INotifyDictionaryChanged\`2 `type`

##### Namespace

Gear.Components

##### Summary

Notifies listeners of dynamic changes, such as when a value is added and removed or the whole dictionary is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of the dictionary's keys |
| TValue | The type of the dictionary's values |

<a name='T-Gear-Components-INotifyDisposalOverridden'></a>
## INotifyDisposalOverridden `type`

##### Namespace

Gear.Components

##### Summary

Notifies clients that the object's disposal has been overridden

<a name='T-Gear-Components-INotifyDisposed'></a>
## INotifyDisposed `type`

##### Namespace

Gear.Components

##### Summary

Notifies clients that the object has been disposed

<a name='T-Gear-Components-INotifyDisposing'></a>
## INotifyDisposing `type`

##### Namespace

Gear.Components

##### Summary

Notifies clients that the object is being disposed

<a name='T-Gear-Components-INotifyGenericCollectionChanged`1'></a>
## INotifyGenericCollectionChanged\`1 `type`

##### Namespace

Gear.Components

##### Summary

Notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the sequence |

<a name='T-Gear-Components-INotifyGenericCollectionChangedEventArgs`1'></a>
## INotifyGenericCollectionChangedEventArgs\`1 `type`

##### Namespace

Gear.Components

##### Summary

Provides data for the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the collection |

<a name='P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-Action'></a>
### Action `property`

##### Summary

Gets the action that caused the event

<a name='P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-NewItems'></a>
### NewItems `property`

##### Summary

Gets the list of new items involved in the change

<a name='P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-NewStartingIndex'></a>
### NewStartingIndex `property`

##### Summary

Gets the index at which the change occurred

<a name='P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-OldItems'></a>
### OldItems `property`

##### Summary

Gets the list of items affected by a [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace'), [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove'), or [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move')action

<a name='P-Gear-Components-INotifyGenericCollectionChangedEventArgs`1-OldStartingIndex'></a>
### OldStartingIndex `property`

##### Summary

Gets the index at which a [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move'), [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove'), or [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')action occurred

<a name='T-Gear-Components-IObservableRangeDictionary`2'></a>
## IObservableRangeDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a generic collection of key/value pairs that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='T-Gear-Components-IRangeDictionary`2'></a>
## IRangeDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a generic collection of key/value pairs that supports bulk operations

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='P-Gear-Components-IRangeDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the element with the specified key

##### Returns

The element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to get or set |

<a name='P-Gear-Components-IRangeDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

<a name='P-Gear-Components-IRangeDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

<a name='M-Gear-Components-IRangeDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-IRangeDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-IRangeDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')contains an element with the specified key

##### Returns

`true`if the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2') |

<a name='M-Gear-Components-IRangeDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRange(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-IRangeDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-IRangeDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-IRangeDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(keyValuePairs) `method`

##### Summary

Replaces elements in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-IRangeDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-IRangeDictionary`2-Reset'></a>
### Reset() `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-IRangeDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### Reset(dictionary) `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-IRangeDictionary`2-TryGetValue-`0,`1@-'></a>
### TryGetValue(key,value) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |
| value | [\`1@](#T-`1@ '`1@') | When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the `value`parameter |

<a name='T-Gear-Components-ISynchronized'></a>
## ISynchronized `type`

##### Namespace

Gear.Components

##### Summary

Represents an object the operations of which occur on a specific [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

<a name='P-Gear-Components-ISynchronized-SynchronizationContext'></a>
### SynchronizationContext `property`

##### Summary

Gets the [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which this object's operations occur

<a name='T-Gear-Components-ISynchronizedObservableRangeDictionary`2'></a>
## ISynchronizedObservableRangeDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a generic collection of key/value pairs the operations of which occur on a specific [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext'), that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='P-Gear-Components-ISynchronizedObservableRangeDictionary`2-CountAsync'></a>
### CountAsync `property`

##### Summary

Gets the number of key-value pairs contained in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddAsync-`0,`1-'></a>
### AddAsync(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The object to use as the key of the element to add |
| value | [\`1](#T-`1 '`1') | The object to use as the value of the element to add |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ClearAsync'></a>
### ClearAsync() `method`

##### Summary

Removes all keys and values from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ContainsKeyAsync-`0-'></a>
### ContainsKeyAsync(key) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ContainsValueAsync-`1-'></a>
### ContainsValueAsync(value) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified value

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | THe value to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRangeAsync(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-GetValueAsync-`0-'></a>
### GetValueAsync(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to get |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAllAsync(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveAsync-`0-'></a>
### RemoveAsync(key) `method`

##### Summary

Removes the element with the specified key from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

`true`if the element is successfully removed; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRangeAsync(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(keyValuePairs) `method`

##### Summary

Replaces elements in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ResetAsync'></a>
### ResetAsync() `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### ResetAsync(dictionary) `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-SetValueAsync-`0,`1-'></a>
### SetValueAsync(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to set |
| value | [\`1](#T-`1 '`1') | The element with the specified key |

<a name='M-Gear-Components-ISynchronizedObservableRangeDictionary`2-TryGetValueAsync-`0-'></a>
### TryGetValueAsync(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key and the value that was retrieved; otherwise, `false`and the default `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='T-Gear-Components-NotifyDictionaryChangedAction'></a>
## NotifyDictionaryChangedAction `type`

##### Namespace

Gear.Components

##### Summary

Describes the action that caused a [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event

<a name='F-Gear-Components-NotifyDictionaryChangedAction-Add'></a>
### Add `constants`

##### Summary

An item was added to the dictionary

<a name='F-Gear-Components-NotifyDictionaryChangedAction-Remove'></a>
### Remove `constants`

##### Summary

An item was removed from the dictionary

<a name='F-Gear-Components-NotifyDictionaryChangedAction-Replace'></a>
### Replace `constants`

##### Summary

An item was replaced in the dictionary

<a name='F-Gear-Components-NotifyDictionaryChangedAction-Reset'></a>
### Reset `constants`

##### Summary

The content of the dictionary was cleared

<a name='T-Gear-Components-NotifyDictionaryChangedEventArgs`2'></a>
## NotifyDictionaryChangedEventArgs\`2 `type`

##### Namespace

Gear.Components

##### Summary

Provides data for the [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction-'></a>
### #ctor(action) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a [Reset](#F-Gear-Components-NotifyDictionaryChangedAction-Reset 'Gear.Components.NotifyDictionaryChangedAction.Reset')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Reset](#F-Gear-Components-NotifyDictionaryChangedAction-Reset 'Gear.Components.NotifyDictionaryChangedAction.Reset')) |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,`0,`1-'></a>
### #ctor(action,key,value) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a one-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Add](#F-Gear-Components-NotifyDictionaryChangedAction-Add 'Gear.Components.NotifyDictionaryChangedAction.Add')or [Remove](#F-Gear-Components-NotifyDictionaryChangedAction-Remove 'Gear.Components.NotifyDictionaryChangedAction.Remove')) |
| key | [\`0](#T-`0 '`0') | The key of the item that is affected by the change |
| value | [\`1](#T-`1 '`1') | The value of the item that is affected by the change |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### #ctor(action,changedItem) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a one-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Add](#F-Gear-Components-NotifyDictionaryChangedAction-Add 'Gear.Components.NotifyDictionaryChangedAction.Add')or [Remove](#F-Gear-Components-NotifyDictionaryChangedAction-Remove 'Gear.Components.NotifyDictionaryChangedAction.Remove')) |
| changedItem | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The item that is affected by the change |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### #ctor(action,changedItems) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a multi-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Add](#F-Gear-Components-NotifyDictionaryChangedAction-Add 'Gear.Components.NotifyDictionaryChangedAction.Add')or [Remove](#F-Gear-Components-NotifyDictionaryChangedAction-Remove 'Gear.Components.NotifyDictionaryChangedAction.Remove')) |
| changedItems | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The items that are affected by the change |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,`0,`1,`1-'></a>
### #ctor(action,key,newValue,oldValue) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a one-item [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')) |
| key | [\`0](#T-`0 '`0') | The key of the item that is affected by the change |
| newValue | [\`1](#T-`1 '`1') | The new value that is replacing the original value |
| oldValue | [\`1](#T-`1 '`1') | The original value that is replaced |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-KeyValuePair{`0,`1},System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### #ctor(action,newItem,oldItem) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a one-item [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')) |
| newItem | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The new key-value pair that is replacing the original key-value pair |
| oldItem | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The original key-value pair that is replaced |

<a name='M-Gear-Components-NotifyDictionaryChangedEventArgs`2-#ctor-Gear-Components-NotifyDictionaryChangedAction,System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### #ctor(action,newItems,oldItems) `constructor`

##### Summary

Initializes a new instance of the [NotifyDictionaryChangedEventArgs\`2](#T-Gear-Components-NotifyDictionaryChangedEventArgs`2 'Gear.Components.NotifyDictionaryChangedEventArgs`2')class that describes a multi-item [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [Gear.Components.NotifyDictionaryChangedAction](#T-Gear-Components-NotifyDictionaryChangedAction 'Gear.Components.NotifyDictionaryChangedAction') | The action that caused the event (this must be set to [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')) |
| newItems | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The new key-value pairs that are replacing the original key-value pairs |
| oldItems | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The original key-value pairs that are replaced |

<a name='P-Gear-Components-NotifyDictionaryChangedEventArgs`2-Action'></a>
### Action `property`

##### Summary

Gets the action that caused the event

<a name='P-Gear-Components-NotifyDictionaryChangedEventArgs`2-NewItems'></a>
### NewItems `property`

##### Summary

Gets the list of new items involved in the change

<a name='P-Gear-Components-NotifyDictionaryChangedEventArgs`2-OldItems'></a>
### OldItems `property`

##### Summary

Gets the list of items affected by a [Replace](#F-Gear-Components-NotifyDictionaryChangedAction-Replace 'Gear.Components.NotifyDictionaryChangedAction.Replace')or [Remove](#F-Gear-Components-NotifyDictionaryChangedAction-Remove 'Gear.Components.NotifyDictionaryChangedAction.Remove')action

<a name='T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1'></a>
## NotifyGenericCollectionChangedEventArgs\`1 `type`

##### Namespace

Gear.Components

##### Summary

Provides data for the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the collection |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction-'></a>
### #ctor(action) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this must be set to [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset')) |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0-'></a>
### #ctor(action,changedItem) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a one-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can be set to [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset'), [Add](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Add 'System.Collections.Specialized.NotifyCollectionChangedAction.Add'), or [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove')) |
| changedItem | [\`0](#T-`0 '`0') | The item that is affected by the change |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,System-Int32-'></a>
### #ctor(action,changedItem,index) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a one-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can be set to [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset'), [Add](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Add 'System.Collections.Specialized.NotifyCollectionChangedAction.Add'), or [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove')) |
| changedItem | [\`0](#T-`0 '`0') | The item that is affected by the change |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index where the change occurred |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(action,changedItems) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a multi-item change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can be set to [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset'), [Add](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Add 'System.Collections.Specialized.NotifyCollectionChangedAction.Add'), or [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove')) |
| changedItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items that are affected by the change |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Int32-'></a>
### #ctor(action,changedItems,startingIndex) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a multi-item change or a [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can be set to [Reset](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Reset 'System.Collections.Specialized.NotifyCollectionChangedAction.Reset'), [Add](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Add 'System.Collections.Specialized.NotifyCollectionChangedAction.Add'), or [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove')) |
| changedItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items affected by the change |
| startingIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index where the change occurred |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,`0-'></a>
### #ctor(action,newItem,oldItem) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a one-item [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')) |
| newItem | [\`0](#T-`0 '`0') | The new item that is replacing the original item |
| oldItem | [\`0](#T-`0 '`0') | The original item that is replaced |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,`0,System-Int32-'></a>
### #ctor(action,newItem,oldItem,index) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a one-item [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')) |
| newItem | [\`0](#T-`0 '`0') | The new item that is replacing the original item |
| oldItem | [\`0](#T-`0 '`0') | The original item that is replaced |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the item being replaced |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(action,newItems,oldItems) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a multi-item [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')) |
| newItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The new items that are replacing the original items |
| oldItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The original items that are replaced |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{`0},System-Int32-'></a>
### #ctor(action,newItems,oldItems,startingIndex) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a multi-item [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')) |
| newItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The new items that are replacing the original items |
| oldItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The original items that are replaced |
| startingIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item of the items that are being replaced |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,`0,System-Int32,System-Int32-'></a>
### #ctor(action,changedItem,index,oldIndex) `constructor`

##### Summary

Initializes a new instance of the [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')class that describes a one-item [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move')change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move')) |
| changedItem | [\`0](#T-`0 '`0') | The item affected by the change |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The new index for the changed item |
| oldIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The old index for the changed item |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-#ctor-System-Collections-Specialized-NotifyCollectionChangedAction,System-Collections-Generic-IEnumerable{`0},System-Int32,System-Int32-'></a>
### #ctor(action,changedItems,index,oldIndex) `constructor`

##### Summary

Initializes a new instance of the NotifyCollectionChangedEventArgs class that describes a multi-item Move change

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| action | [System.Collections.Specialized.NotifyCollectionChangedAction](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction 'System.Collections.Specialized.NotifyCollectionChangedAction') | The action that caused the event (this can only be set to [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move')) |
| changedItems | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items affected by the change |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The new index for the changed items |
| oldIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The old index for the changed items |

<a name='P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-Action'></a>
### Action `property`

##### Summary

Gets the action that caused the event

<a name='P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-NewItems'></a>
### NewItems `property`

##### Summary

Gets the list of new items involved in the change

<a name='P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-NewStartingIndex'></a>
### NewStartingIndex `property`

##### Summary

Gets the index at which the change occurred

<a name='P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-OldItems'></a>
### OldItems `property`

##### Summary

Gets the list of items affected by a [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace'), [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove'), or [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move')action

<a name='P-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-OldStartingIndex'></a>
### OldStartingIndex `property`

##### Summary

Gets the index at which a [Move](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Move 'System.Collections.Specialized.NotifyCollectionChangedAction.Move'), [Remove](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Remove 'System.Collections.Specialized.NotifyCollectionChangedAction.Remove'), or [Replace](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedAction.Replace 'System.Collections.Specialized.NotifyCollectionChangedAction.Replace')action occurred

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-op_Explicit-System-Collections-Specialized-NotifyCollectionChangedEventArgs-~Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}'></a>
### op_Explicit(e) `method`

##### Summary

Defines an explicit conversion of a [NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs')to a [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Collections.Specialized.NotifyCollectionChangedEventArgs)~Gear.Components.NotifyGenericCollectionChangedEventArgs{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs)~Gear.Components.NotifyGenericCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs)~Gear.Components.NotifyGenericCollectionChangedEventArgs{`0}') | The [NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs') |

<a name='M-Gear-Components-NotifyGenericCollectionChangedEventArgs`1-op_Implicit-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}-~System-Collections-Specialized-NotifyCollectionChangedEventArgs'></a>
### op_Implicit(e) `method`

##### Summary

Defines an implicit conversion of a [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1')to a [NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyGenericCollectionChangedEventArgs{\`0})~System.Collections.Specialized.NotifyCollectionChangedEventArgs](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}-~System-Collections-Specialized-NotifyCollectionChangedEventArgs 'Gear.Components.NotifyGenericCollectionChangedEventArgs{`0})~System.Collections.Specialized.NotifyCollectionChangedEventArgs') | The [NotifyGenericCollectionChangedEventArgs\`1](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs`1 'Gear.Components.NotifyGenericCollectionChangedEventArgs`1') |

<a name='T-Gear-Components-NotifyGenericCollectionChangedEventHandler`1'></a>
## NotifyGenericCollectionChangedEventHandler\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents the method that handles the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [T:Gear.Components.NotifyGenericCollectionChangedEventHandler\`1](#T-T-Gear-Components-NotifyGenericCollectionChangedEventHandler`1 'T:Gear.Components.NotifyGenericCollectionChangedEventHandler`1') | The object that raised the event |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of the elements in the collection |

<a name='T-Gear-Components-ObservableDictionary`2'></a>
## ObservableDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a collection of keys and values that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of the keys in the dictionary |
| TValue | The type of the values in the dictionary |

<a name='M-Gear-Components-ObservableDictionary`2-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that is empty, has the default initial capacity, and uses the default equality comparer for the key type

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(dictionary) `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')and uses the default equality comparer for the key type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2') |

<a name='M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(comparer) `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that is empty, has the default initial capacity, and uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-ObservableDictionary`2-#ctor-System-Int32-'></a>
### #ctor(capacity) `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that is empty, has the specified initial capacity, and uses the default equality comparer for the key type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')can contain |

<a name='M-Gear-Components-ObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')and uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2') |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-ObservableDictionary`2-#ctor-System-Int32,System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(capacity,comparer) `constructor`

##### Summary

Initializes a new instance of the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')class that is empty, has the specified initial capacity, and uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')can contain |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='P-Gear-Components-ObservableDictionary`2-Comparer'></a>
### Comparer `property`

##### Summary

Gets the [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')that is used to determine equality of keys for the dictionary

<a name='P-Gear-Components-ObservableDictionary`2-Count'></a>
### Count `property`

##### Summary

Gets the number of elements in the collection

<a name='P-Gear-Components-ObservableDictionary`2-DictionaryIsReadOnly'></a>
### DictionaryIsReadOnly `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')is read-only

<a name='P-Gear-Components-ObservableDictionary`2-GenericCollectionIsReadOnly'></a>
### GenericCollectionIsReadOnly `property`

##### Summary

Gets a value indicating whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')is read-only

<a name='P-Gear-Components-ObservableDictionary`2-IsCollectionSynchronized'></a>
### IsCollectionSynchronized `property`

##### Summary

Gets a value that indicates whether access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')is synchronized (thread safe)

<a name='P-Gear-Components-ObservableDictionary`2-IsFixedSize'></a>
### IsFixedSize `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')has a fixed size

<a name='P-Gear-Components-ObservableDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the value associated with the specified key

##### Returns

The value associated with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the value to get or set |

<a name='P-Gear-Components-ObservableDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableDictionary`2-KeysCollection'></a>
### KeysCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the keys of the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-ObservableDictionary`2-KeysGenericCollection'></a>
### KeysGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableDictionary`2-KeysGenericEnumerable'></a>
### KeysGenericEnumerable `property`

##### Summary

Gets a collection containing the keys of the [IReadOnlyDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary`2 'System.Collections.Generic.IReadOnlyDictionary`2')

<a name='P-Gear-Components-ObservableDictionary`2-SyncRoot'></a>
### SyncRoot `property`

##### Summary

Gets an object that can be used to synchronize access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')

<a name='P-Gear-Components-ObservableDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableDictionary`2-ValuesCollection'></a>
### ValuesCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the values in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-ObservableDictionary`2-ValuesGenericCollection'></a>
### ValuesGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableDictionary`2-ValuesGenericEnumerable'></a>
### ValuesGenericEnumerable `property`

##### Summary

Gets an enumerable collection that contains the values in the read-only dictionary

<a name='M-Gear-Components-ObservableDictionary`2-Add-`0,`1-'></a>
### Add(key,value) `method`

##### Summary

Adds the specified key and value to the dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to add |
| value | [\`1](#T-`1 '`1') | The value of the element to add |

<a name='M-Gear-Components-ObservableDictionary`2-Add-System-Object,System-Object-'></a>
### Add(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the key of the element to add |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the value of the element to add |

<a name='M-Gear-Components-ObservableDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Add(item) `method`

##### Summary

Adds an item to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to add to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableDictionary`2-Clear'></a>
### Clear() `method`

##### Summary

Removes all keys and values from the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-Contains-System-Object-'></a>
### Contains(key) `method`

##### Summary

Determines whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains the specified key

##### Returns

`true`if the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key to locate in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary') |

<a name='M-Gear-Components-ObservableDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Contains(item) `method`

##### Summary

Determines whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')contains a specific value

##### Returns

`true`if `item`is found in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to locate in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key

##### Returns

`true`if the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') |

<a name='M-Gear-Components-ObservableDictionary`2-ContainsValue-`1-'></a>
### ContainsValue(value) `method`

##### Summary

Determines whether the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')contains a specific value

##### Returns

`true`if the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')contains an element with the specified value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | The value to locate in the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2') |

<a name='M-Gear-Components-ObservableDictionary`2-CopyTo-System-Array,System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-ObservableDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32-'></a>
### CopyTo(array,arrayIndex) `method`

##### Summary

Copies the elements of the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Collections.Generic.KeyValuePair{\`0,\`1}[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}[]') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| arrayIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-ObservableDictionary`2-GetDictionaryEnumerator'></a>
### GetDictionaryEnumerator() `method`

##### Summary

Returns an [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Returns

An [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-GetEnumerator'></a>
### GetEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Returns

A [Enumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary`2.Enumerator 'System.Collections.Generic.Dictionary`2.Enumerator')structure for the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-GetKeyValuePairEnumerator'></a>
### GetKeyValuePairEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the collection

##### Returns

An enumerator that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-GetNonGenericEnumerator'></a>
### GetNonGenericEnumerator() `method`

##### Summary

Returns an enumerator that iterates through a collection

##### Returns

An [IEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IEnumerator 'System.Collections.IEnumerator')object that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRange(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-ObservableDictionary`2-GetValue-System-Object-'></a>
### GetValue(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key, or `null`if the key does not exist

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to get |

<a name='M-Gear-Components-ObservableDictionary`2-NotifyCountChanged'></a>
### NotifyCountChanged() `method`

##### Summary

Raises the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event for the [Count](#P-Gear-Components-ObservableDictionary`2-Count 'Gear.Components.ObservableDictionary`2.Count')property

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-NotifyCountChanging'></a>
### NotifyCountChanging() `method`

##### Summary

Raises the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event for the [Count](#P-Gear-Components-ObservableDictionary`2-Count 'Gear.Components.ObservableDictionary`2.Count')property

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-OnChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}-'></a>
### OnChanged(e) `method`

##### Summary

Calls [OnDictionaryChanged](#M-Gear-Components-ObservableDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableDictionary`2.OnDictionaryChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')and also calls [OnCollectionChanged](#M-Gear-Components-ObservableDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.ObservableDictionary`2.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)'), [OnDictionaryChangedBoxed](#M-Gear-Components-ObservableDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}- 'Gear.Components.ObservableDictionary`2.OnDictionaryChangedBoxed(Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object})'), and [OnGenericCollectionChanged](#M-Gear-Components-ObservableDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableDictionary`2.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}})')when applicable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{\`0,\`1}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1} 'Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1}') | The event arguments for [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged') |

<a name='M-Gear-Components-ObservableDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs-'></a>
### OnCollectionChanged(e) `method`

##### Summary

Raises the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Collections.Specialized.NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs') | The event arguments |

<a name='M-Gear-Components-ObservableDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}-'></a>
### OnDictionaryChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{\`0,\`1}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1} 'Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1}') | The event arguments |

<a name='M-Gear-Components-ObservableDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}-'></a>
### OnDictionaryChangedBoxed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyDictionaryChanged-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged.DictionaryChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object} 'Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object}') | The event arguments |

<a name='M-Gear-Components-ObservableDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### OnGenericCollectionChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{\`0,\`1}}](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}} 'Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}}') |  |

<a name='M-Gear-Components-ObservableDictionary`2-Remove-`0-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

##### Returns

`true`if the element is successfully removed; otherwise, `false`(this method also returns `false`if key was not found in the original [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'))

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-ObservableDictionary`2-Remove-System-Object-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to remove |

<a name='M-Gear-Components-ObservableDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Remove(item) `method`

##### Summary

Removes the first occurrence of a specific object from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Returns

`true`if item was successfully removed from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to remove from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-ObservableDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-ObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(keyValuePairs) `method`

##### Summary

Replaces elements in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-ObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableDictionary`2-Reset'></a>
### Reset() `method`

##### Summary

Reinitializes the hash table used internally by the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### Reset(dictionary) `method`

##### Summary

Reinitializes the hash table used internally by the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-ObservableDictionary`2-SetValue-System-Object,System-Object-'></a>
### SetValue(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to set |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The new value for the element |

<a name='M-Gear-Components-ObservableDictionary`2-TryGetValue-`0,`1@-'></a>
### TryGetValue(key,value) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |
| value | [\`1@](#T-`1@ '`1@') | When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the `value`parameter |

<a name='M-Gear-Components-ObservableDictionary`2-TryGetValue-`0-'></a>
### TryGetValue(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key and the value that was found; otherwise, `false`and the default value of `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='T-Gear-Components-ObservableSortedDictionary`2'></a>
## ObservableSortedDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a collection of key/value pairs that are sorted on the key, that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of the keys in the dictionary |
| TValue | The type of the values in the dictionary |

<a name='M-Gear-Components-ObservableSortedDictionary`2-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')class that is empty and uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(comparer) `constructor`

##### Summary

Initializes a new instance of the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')class that is empty and uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(dictionary) `constructor`

##### Summary

Initializes a new instance of the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')and uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')and uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2') |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='P-Gear-Components-ObservableSortedDictionary`2-Comparer'></a>
### Comparer `property`

##### Summary

Gets the [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')used to order the elements of the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-Count'></a>
### Count `property`

##### Summary

Gets the number of elements in the collection

<a name='P-Gear-Components-ObservableSortedDictionary`2-DictionaryIsReadOnly'></a>
### DictionaryIsReadOnly `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')is read-only

<a name='P-Gear-Components-ObservableSortedDictionary`2-GenericCollectionIsReadOnly'></a>
### GenericCollectionIsReadOnly `property`

##### Summary

Gets a value indicating whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')is read-only

<a name='P-Gear-Components-ObservableSortedDictionary`2-IsCollectionSynchronized'></a>
### IsCollectionSynchronized `property`

##### Summary

Gets a value that indicates whether access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')is synchronized (thread safe)

<a name='P-Gear-Components-ObservableSortedDictionary`2-IsFixedSize'></a>
### IsFixedSize `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')has a fixed size

<a name='P-Gear-Components-ObservableSortedDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the value associated with the specified key

##### Returns

The value associated with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the value to get or set |

<a name='P-Gear-Components-ObservableSortedDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-KeysCollection'></a>
### KeysCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the keys of the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-ObservableSortedDictionary`2-KeysGenericCollection'></a>
### KeysGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-KeysGenericEnumerable'></a>
### KeysGenericEnumerable `property`

##### Summary

Gets a collection containing the keys of the [IReadOnlyDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary`2 'System.Collections.Generic.IReadOnlyDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-SyncRoot'></a>
### SyncRoot `property`

##### Summary

Gets an object that can be used to synchronize access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')

<a name='P-Gear-Components-ObservableSortedDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-ValuesCollection'></a>
### ValuesCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the values in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-ObservableSortedDictionary`2-ValuesGenericCollection'></a>
### ValuesGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-ObservableSortedDictionary`2-ValuesGenericEnumerable'></a>
### ValuesGenericEnumerable `property`

##### Summary

Gets a collection containing the values in the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

<a name='M-Gear-Components-ObservableSortedDictionary`2-Add-`0,`1-'></a>
### Add(key,value) `method`

##### Summary

Adds the specified key and value to the dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to add |
| value | [\`1](#T-`1 '`1') | The value of the element to add |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Add-System-Object,System-Object-'></a>
### Add(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the key of the element to add |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the value of the element to add |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Add(item) `method`

##### Summary

Adds an item to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to add to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableSortedDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Clear'></a>
### Clear() `method`

##### Summary

Removes all elements from the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-Contains-System-Object-'></a>
### Contains(key) `method`

##### Summary

Determines whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains the specified key

##### Returns

`true`if the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key to locate in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Contains(item) `method`

##### Summary

Determines whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')contains a specific value

##### Returns

`true`if `item`is found in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to locate in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key

##### Returns

`true`if the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-ContainsValue-`1-'></a>
### ContainsValue(value) `method`

##### Summary

Determines whether the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')contains an element with the specified value

##### Returns

`true`if the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')contains an element with the specified value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | The value to locate in the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-CopyTo-System-Array,System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-ObservableSortedDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Collections.Generic.KeyValuePair{\`0,\`1}[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}[]') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetDictionaryEnumerator'></a>
### GetDictionaryEnumerator() `method`

##### Summary

Returns an [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Returns

An [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetEnumerator'></a>
### GetEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')

##### Returns

A [Enumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.SortedDictionary`2.Enumerator 'System.Collections.Generic.SortedDictionary`2.Enumerator')for the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetKeyValuePairEnumerator'></a>
### GetKeyValuePairEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the collection

##### Returns

An enumerator that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetNonGenericEnumerator'></a>
### GetNonGenericEnumerator() `method`

##### Summary

Returns an enumerator that iterates through a collection

##### Returns

An [IEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IEnumerator 'System.Collections.IEnumerator')object that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRange(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-ObservableSortedDictionary`2-GetValue-System-Object-'></a>
### GetValue(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key, or `null`if the key does not exist

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to get |

<a name='M-Gear-Components-ObservableSortedDictionary`2-NotifyCountChanged'></a>
### NotifyCountChanged() `method`

##### Summary

Raises the [](#E-System-ComponentModel-INotifyPropertyChanged-PropertyChanged 'System.ComponentModel.INotifyPropertyChanged.PropertyChanged')event for the [Count](#P-Gear-Components-ObservableSortedDictionary`2-Count 'Gear.Components.ObservableSortedDictionary`2.Count')property

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-NotifyCountChanging'></a>
### NotifyCountChanging() `method`

##### Summary

Raises the [](#E-System-ComponentModel-INotifyPropertyChanging-PropertyChanging 'System.ComponentModel.INotifyPropertyChanging.PropertyChanging')event for the [Count](#P-Gear-Components-ObservableSortedDictionary`2-Count 'Gear.Components.ObservableSortedDictionary`2.Count')property

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-OnChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}-'></a>
### OnChanged(e) `method`

##### Summary

Calls [OnDictionaryChanged](#M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}- 'Gear.Components.ObservableSortedDictionary`2.OnDictionaryChanged(Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1})')and also calls [OnCollectionChanged](#M-Gear-Components-ObservableSortedDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs- 'Gear.Components.ObservableSortedDictionary`2.OnCollectionChanged(System.Collections.Specialized.NotifyCollectionChangedEventArgs)'), [OnDictionaryChangedBoxed](#M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}- 'Gear.Components.ObservableSortedDictionary`2.OnDictionaryChangedBoxed(Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object})'), and [OnGenericCollectionChanged](#M-Gear-Components-ObservableSortedDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}- 'Gear.Components.ObservableSortedDictionary`2.OnGenericCollectionChanged(Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}})')when applicable

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{\`0,\`1}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1} 'Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1}') | The event arguments for [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs-'></a>
### OnCollectionChanged(e) `method`

##### Summary

Raises the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Collections.Specialized.NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs') | The event arguments |

<a name='M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChanged-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1}-'></a>
### OnDictionaryChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyDictionaryChanged`2-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged`2.DictionaryChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{\`0,\`1}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{`0,`1} 'Gear.Components.NotifyDictionaryChangedEventArgs{`0,`1}') | The event arguments |

<a name='M-Gear-Components-ObservableSortedDictionary`2-OnDictionaryChangedBoxed-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object}-'></a>
### OnDictionaryChangedBoxed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyDictionaryChanged-DictionaryChanged 'Gear.Components.INotifyDictionaryChanged.DictionaryChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object}](#T-Gear-Components-NotifyDictionaryChangedEventArgs{System-Object,System-Object} 'Gear.Components.NotifyDictionaryChangedEventArgs{System.Object,System.Object}') | The event arguments |

<a name='M-Gear-Components-ObservableSortedDictionary`2-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### OnGenericCollectionChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{\`0,\`1}}](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs{System-Collections-Generic-KeyValuePair{`0,`1}} 'Gear.Components.NotifyGenericCollectionChangedEventArgs{System.Collections.Generic.KeyValuePair{`0,`1}}') |  |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Remove-`0-'></a>
### Remove(key) `method`

##### Summary

Removes the value with the specified key from the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Returns

`true`if the element is successfully found and removed; otherwise, `false`(this method returns false if key is not found in the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2'))

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Remove-System-Object-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to remove |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Remove(item) `method`

##### Summary

Removes the first occurrence of a specific object from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Returns

`true`if item was successfully removed from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to remove from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-ObservableSortedDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-ObservableSortedDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-ObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(keyValuePairs) `method`

##### Summary

Replaces elements in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-ObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-ObservableSortedDictionary`2-Reset'></a>
### Reset() `method`

##### Summary

Reinitializes the binary search tree used internally by the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-ObservableSortedDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### Reset(dictionary) `method`

##### Summary

Reinitializes the binary search tree used internally by the [ObservableSortedDictionary\`2](#T-Gear-Components-ObservableSortedDictionary`2 'Gear.Components.ObservableSortedDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-ObservableSortedDictionary`2-SetValue-System-Object,System-Object-'></a>
### SetValue(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to set |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The new value for the element |

<a name='M-Gear-Components-ObservableSortedDictionary`2-TryGetValue-`0,`1@-'></a>
### TryGetValue(key,value) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |
| value | [\`1@](#T-`1@ '`1@') | When this method returns, the value associated with the specified key, if the key is found; otherwise, the default value for the type of the `value`parameter |

<a name='M-Gear-Components-ObservableSortedDictionary`2-TryGetValue-`0-'></a>
### TryGetValue(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key and the value that was found; otherwise, `false`and the default value of `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='T-Gear-Components-OverridableAsyncDisposable'></a>
## OverridableAsyncDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources asynchronously

<a name='P-Gear-Components-OverridableAsyncDisposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableAsyncDisposable-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-OverridableAsyncDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-OverridableAsyncDisposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableAsyncDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposable-DisposalOverridden 'Gear.Components.OverridableAsyncDisposable.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposable-Disposed 'Gear.Components.OverridableAsyncDisposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposable-Disposing 'Gear.Components.OverridableAsyncDisposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier'></a>
## OverridableAsyncDisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources asynchronously and notifying about property changes

<a name='P-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-DisposalOverridden 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-Disposed 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-Disposing 'Gear.Components.OverridableAsyncDisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableAsyncDisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-OverridableDisposable'></a>
## OverridableDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources asynchronously or synchronously

<a name='P-Gear-Components-OverridableDisposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableDisposable-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableDisposable-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-OverridableDisposable-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-OverridableDisposable-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-OverridableDisposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposable-DisposalOverridden 'Gear.Components.OverridableDisposable.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposable-Disposed 'Gear.Components.OverridableDisposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposable-Disposing 'Gear.Components.OverridableDisposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-OverridableDisposablePropertyChangeNotifier'></a>
## OverridableDisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources asynchronously or synchronously and notifying about property changes

<a name='P-Gear-Components-OverridableDisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-DisposeAsync-System-Threading-CancellationToken-'></a>
### DisposeAsync(cancellationToken) `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.OperationCanceledException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.OperationCanceledException 'System.OperationCanceledException') | Disposal was interrupted by a cancellation request |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-DisposeAsync-System-Boolean,System-Threading-CancellationToken-'></a>
### DisposeAsync(disposing,cancellationToken) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |
| cancellationToken | [System.Threading.CancellationToken](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.CancellationToken 'System.Threading.CancellationToken') | A token that can be used to attempt to cancel disposal |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposablePropertyChangeNotifier-DisposalOverridden 'Gear.Components.OverridableDisposablePropertyChangeNotifier.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposablePropertyChangeNotifier-Disposed 'Gear.Components.OverridableDisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableDisposablePropertyChangeNotifier-Disposing 'Gear.Components.OverridableDisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableDisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-OverridableSyncDisposable'></a>
## OverridableSyncDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources synchronously

<a name='P-Gear-Components-OverridableSyncDisposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableSyncDisposable-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableSyncDisposable-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-OverridableSyncDisposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableSyncDisposable-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposable-DisposalOverridden 'Gear.Components.OverridableSyncDisposable.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposable-Disposed 'Gear.Components.OverridableSyncDisposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposable-Disposing 'Gear.Components.OverridableSyncDisposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier'></a>
## OverridableSyncDisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides an overridable mechanism for releasing unmanaged resources synchronously and notifying about property changes

<a name='P-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Returns

true if disposal completed; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposalOverridden-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposalOverridden(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-DisposalOverridden 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.DisposalOverridden')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Disposed 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-Disposing 'Gear.Components.OverridableSyncDisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-OverridableSyncDisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-PropertyChangeNotifier'></a>
## PropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for notifying about property changes

<a name='M-Gear-Components-PropertyChangeNotifier-OnPropertyChanged-System-ComponentModel-PropertyChangedEventArgs-'></a>
### OnPropertyChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanged 'Gear.Components.PropertyChangeNotifier.PropertyChanged')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.ComponentModel.PropertyChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.PropertyChangedEventArgs 'System.ComponentModel.PropertyChangedEventArgs') | The arguments of the event |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `e`is null |

<a name='M-Gear-Components-PropertyChangeNotifier-OnPropertyChanged-System-String-'></a>
### OnPropertyChanged(propertyName) `method`

##### Summary

Notifies that a property changed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property that changed |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `propertyName`is null |

<a name='M-Gear-Components-PropertyChangeNotifier-OnPropertyChanging-System-ComponentModel-PropertyChangingEventArgs-'></a>
### OnPropertyChanging(e) `method`

##### Summary

Raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanging 'Gear.Components.PropertyChangeNotifier.PropertyChanging')event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.ComponentModel.PropertyChangingEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ComponentModel.PropertyChangingEventArgs 'System.ComponentModel.PropertyChangingEventArgs') | The arguments of the event |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `e`is null |

<a name='M-Gear-Components-PropertyChangeNotifier-OnPropertyChanging-System-String-'></a>
### OnPropertyChanging(propertyName) `method`

##### Summary

Notifies that a property is changing

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property that is changing |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | `propertyName`is null |

<a name='M-Gear-Components-PropertyChangeNotifier-SetBackedProperty``1-``0@,``0,System-String-'></a>
### SetBackedProperty\`\`1(backingField,value,propertyName) `method`

##### Summary

Compares a property's backing field and a new value for inequality, and when they are unequal, raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanging 'Gear.Components.PropertyChangeNotifier.PropertyChanging')event, sets the backing field to the new value, and then raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanged 'Gear.Components.PropertyChangeNotifier.PropertyChanged')event

##### Returns

true if `backingField`was unequal to `value`; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| backingField | [\`\`0@](#T-``0@ '``0@') | A reference to the backing field of the property |
| value | [\`\`0](#T-``0 '``0') | The new value |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TValue | The type of the property |

<a name='M-Gear-Components-PropertyChangeNotifier-SetBackedProperty``1-``0@,``0@,System-String-'></a>
### SetBackedProperty\`\`1(backingField,value,propertyName) `method`

##### Summary

Compares a property's backing field and a new value for inequality, and when they are unequal, raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanging 'Gear.Components.PropertyChangeNotifier.PropertyChanging')event, sets the backing field to the new value, and then raises the [](#E-Gear-Components-PropertyChangeNotifier-PropertyChanged 'Gear.Components.PropertyChangeNotifier.PropertyChanged')event

##### Returns

true if `backingField`was unequal to `value`; otherwise, false

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| backingField | [\`\`0@](#T-``0@ '``0@') | A reference to the backing field of the property |
| value | [\`\`0@](#T-``0@ '``0@') | The new value |
| propertyName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the property |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TValue | The type of the property |

<a name='T-Gear-Components-RangeObservableCollection`1'></a>
## RangeObservableCollection\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents a dynamic data collection that supports bulk operations and provides notifications when items get added, removed, or when the whole list is refreshed

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the collection |

<a name='M-Gear-Components-RangeObservableCollection`1-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')class

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-RangeObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(collection) `constructor`

##### Summary

Initializes a new instance of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')class that contains elements copied from the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection from which the elements are copied |

<a name='M-Gear-Components-RangeObservableCollection`1-AddRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### AddRange(items) `method`

##### Summary

Adds objects to the end of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to be added to the end of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1') |

<a name='M-Gear-Components-RangeObservableCollection`1-AddRange-System-Collections-Generic-IList{`0}-'></a>
### AddRange(items) `method`

##### Summary

Adds objects to the end of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to be added to the end of the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1') |

<a name='M-Gear-Components-RangeObservableCollection`1-GetAndRemoveAt-System-Int32-'></a>
### GetAndRemoveAt(index) `method`

##### Summary

Gets the element at the specified index and removes it from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element |

<a name='M-Gear-Components-RangeObservableCollection`1-GetRange-System-Int32,System-Int32-'></a>
### GetRange(index,count) `method`

##### Summary

Gets the elements in the range starting at the specified index and of the specified length

##### Returns

The elements in the range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the element at the start of the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of elements in the range |

<a name='M-Gear-Components-RangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### InsertRange(index,items) `method`

##### Summary

Inserts elements into the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to insert |

<a name='M-Gear-Components-RangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IList{`0}-'></a>
### InsertRange(index,items) `method`

##### Summary

Inserts elements into the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to insert |

<a name='M-Gear-Components-RangeObservableCollection`1-MoveRange-System-Int32,System-Int32,System-Int32-'></a>
### MoveRange(oldStartIndex,newStartIndex,count) `method`

##### Summary

Moves the items at the specified index to a new location in the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the location of the items to be moved |
| newStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the new location of the items |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items to move |

<a name='M-Gear-Components-RangeObservableCollection`1-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs-'></a>
### OnCollectionChanged(e) `method`

##### Summary

Raises the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event with the provided arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Collections.Specialized.NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs') | Arguments of the event being raised |

<a name='M-Gear-Components-RangeObservableCollection`1-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}-'></a>
### OnGenericCollectionChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event with the provided arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyGenericCollectionChangedEventArgs{\`0}](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0} 'Gear.Components.NotifyGenericCollectionChangedEventArgs{`0}') | Arguments of the event being raised |

<a name='M-Gear-Components-RangeObservableCollection`1-RemoveAll-System-Func{`0,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes all object from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')that satisfy the `predicate`

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Boolean}') | A predicate used to determine whether to remove an object from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1') |

<a name='M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(items) `method`

##### Summary

Removes the specified items from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items to be removed |

<a name='M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Collections-Generic-IList{`0}-'></a>
### RemoveRange(items) `method`

##### Summary

Removes the specified items from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The items to be removed |

<a name='M-Gear-Components-RangeObservableCollection`1-RemoveRange-System-Int32,System-Int32-'></a>
### RemoveRange(index,count) `method`

##### Summary

Removes the specified range of items from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |

<a name='M-Gear-Components-RangeObservableCollection`1-Replace-System-Int32,`0-'></a>
### Replace(index,item) `method`

##### Summary

Replaces the item with the specified index with a specified item

##### Returns

The item that was replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the item to be replaced |
| item | [\`0](#T-`0 '`0') | The replacement item |

<a name='M-Gear-Components-RangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceAll(items) `method`

##### Summary

Replace all items in the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-RangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IList{`0}-'></a>
### ReplaceAll(items) `method`

##### Summary

Replace all items in the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The collection of replacement items |

<a name='M-Gear-Components-RangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceRange(index,count,collection) `method`

##### Summary

Replaces the specified range of items from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')with the items in the specified collection

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-RangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IList{`0}-'></a>
### ReplaceRange(index,count,list) `method`

##### Summary

Replaces the specified range of items from the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')with the items in the specified list

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| list | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The list of replacement items |

<a name='M-Gear-Components-RangeObservableCollection`1-Reset-System-Collections-Generic-IEnumerable{`0}-'></a>
### Reset(newCollection) `method`

##### Summary

Resets the [RangeObservableCollection\`1](#T-Gear-Components-RangeObservableCollection`1 'Gear.Components.RangeObservableCollection`1')with the specified collection of items

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| newCollection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of items |

<a name='T-Gear-Components-SyncDisposable'></a>
## SyncDisposable `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources synchronously

<a name='P-Gear-Components-SyncDisposable-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-SyncDisposable-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SyncDisposable-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-SyncDisposable-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SyncDisposable-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-SyncDisposable-Disposed 'Gear.Components.SyncDisposable.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-SyncDisposable-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-SyncDisposable-Disposing 'Gear.Components.SyncDisposable.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-SyncDisposable-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-SyncDisposablePropertyChangeNotifier'></a>
## SyncDisposablePropertyChangeNotifier `type`

##### Namespace

Gear.Components

##### Summary

Provides a mechanism for releasing unmanaged resources synchronously and notifying about property changes

<a name='P-Gear-Components-SyncDisposablePropertyChangeNotifier-IsDisposed'></a>
### IsDisposed `property`

##### Summary

Gets whether this object has been disposed

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-Dispose'></a>
### Dispose() `method`

##### Summary

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

Frees, releases, or resets unmanaged resources

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | false if invoked by the finalizer because the object is being garbage collected; otherwise, true |

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-Finalize'></a>
### Finalize() `method`

##### Summary

Finalizes this object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-OnDisposed-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposed(e) `method`

##### Summary

Raises the [](#E-Gear-Components-SyncDisposablePropertyChangeNotifier-Disposed 'Gear.Components.SyncDisposablePropertyChangeNotifier.Disposed')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-OnDisposing-Gear-Components-DisposalNotificationEventArgs-'></a>
### OnDisposing(e) `method`

##### Summary

Raises the [](#E-Gear-Components-SyncDisposablePropertyChangeNotifier-Disposing 'Gear.Components.SyncDisposablePropertyChangeNotifier.Disposing')event with the specified arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.DisposalNotificationEventArgs](#T-Gear-Components-DisposalNotificationEventArgs 'Gear.Components.DisposalNotificationEventArgs') | The event arguments |

<a name='M-Gear-Components-SyncDisposablePropertyChangeNotifier-ThrowIfDisposed'></a>
### ThrowIfDisposed() `method`

##### Summary

Ensure the object has not been disposed

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | The object has already been disposed |

<a name='T-Gear-Components-Synchronization'></a>
## Synchronization `type`

##### Namespace

Gear.Components

##### Summary

Provides general utilities for synchronization

<a name='P-Gear-Components-Synchronization-DefaultSynchronizationContext'></a>
### DefaultSynchronizationContext `property`

##### Summary

Gets the synchronization context that is used by methods in this library that require one when [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')is `null`

<a name='T-Gear-Components-SynchronizedExtensions'></a>
## SynchronizedExtensions `type`

##### Namespace

Gear.Components

##### Summary

Provides extensions for executing operations with instances of [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')and [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized')

<a name='M-Gear-Components-SynchronizedExtensions-Execute-System-Threading-SynchronizationContext,System-Action-'></a>
### Execute(synchronizationContext,action) `method`

##### Summary

Executes the specified `action`on the specified `synchronizationContext`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-Execute-Gear-Components-ISynchronized,System-Action-'></a>
### Execute(synchronizable,action) `method`

##### Summary

Executes the specified `action`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-Execute``1-System-Threading-SynchronizationContext,System-Func{``0}-'></a>
### Execute\`\`1(synchronizationContext,func) `method`

##### Summary

Executes the specified `func`on the `synchronizationContext`and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-Execute``1-Gear-Components-ISynchronized,System-Func{``0}-'></a>
### Execute\`\`1(synchronizable,func) `method`

##### Summary

Executes the specified `func`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync-System-Threading-SynchronizationContext,System-Action-'></a>
### ExecuteAsync(synchronizationContext,action) `method`

##### Summary

Executes the specified `action`on the specified `synchronizationContext`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync-Gear-Components-ISynchronized,System-Action-'></a>
### ExecuteAsync(synchronizable,action) `method`

##### Summary

Executes the specified `action`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync-System-Threading-SynchronizationContext,System-Func{System-Threading-Tasks-Task}-'></a>
### ExecuteAsync(synchronizationContext,asyncAction) `method`

##### Summary

Executes the specified `asyncAction`on the specified `synchronizationContext`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task}-'></a>
### ExecuteAsync(synchronizable,asyncAction) `method`

##### Summary

Executes the specified `asyncAction`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-System-Threading-SynchronizationContext,System-Func{``0}-'></a>
### ExecuteAsync\`\`1(synchronizationContext,func) `method`

##### Summary

Executes the specified `func`on the `synchronizationContext`and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-Gear-Components-ISynchronized,System-Func{``0}-'></a>
### ExecuteAsync\`\`1(synchronizable,func) `method`

##### Summary

Executes the specified `func`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-System-Threading-SynchronizationContext,System-Func{System-Threading-Tasks-Task{``0}}-'></a>
### ExecuteAsync\`\`1(synchronizationContext,asyncFunc) `method`

##### Summary

Executes the specified `asyncFunc`on the specified `synchronizationContext`and returns the result

##### Returns

The result of `asyncFunc`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') |
| asyncFunc | [System.Func{System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task{``0}}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1')that returns a value |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `asyncFunc` |

<a name='M-Gear-Components-SynchronizedExtensions-ExecuteAsync``1-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task{``0}}-'></a>
### ExecuteAsync\`\`1(synchronizable,asyncFunc) `method`

##### Summary

Executes the specified `asyncFunc`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`and returns the result

##### Returns

The result of `asyncFunc`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| asyncFunc | [System.Func{System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task{``0}}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1')that returns a value |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `asyncFunc` |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecute-Gear-Components-ISynchronized,System-Action-'></a>
### SequentialExecute(synchronizable,action) `method`

##### Summary

Executes the specified `action`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecute``1-Gear-Components-ISynchronized,System-Func{``0}-'></a>
### SequentialExecute\`\`1(synchronizable,func) `method`

##### Summary

Executes the specified `func`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`) and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync-Gear-Components-ISynchronized,System-Action-'></a>
### SequentialExecuteAsync(synchronizable,action) `method`

##### Summary

Executes the specified `action`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| action | [System.Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') | The [Action](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Action 'System.Action') |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task}-'></a>
### SequentialExecuteAsync(synchronizable,asyncAction) `method`

##### Summary

Executes the specified `asyncAction`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| asyncAction | [System.Func{System.Threading.Tasks.Task}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync``1-Gear-Components-ISynchronized,System-Func{``0}-'></a>
### SequentialExecuteAsync\`\`1(synchronizable,func) `method`

##### Summary

Executes the specified `func`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`) and returns the result

##### Returns

The result of `func`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| func | [System.Func{\`\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{``0}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1') |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `func` |

<a name='M-Gear-Components-SynchronizedExtensions-SequentialExecuteAsync``1-Gear-Components-ISynchronized,System-Func{System-Threading-Tasks-Task{``0}}-'></a>
### SequentialExecuteAsync\`\`1(synchronizable,asyncFunc) `method`

##### Summary

Executes the specified `asyncFunc`on the [SynchronizationContext](#P-Gear-Components-ISynchronized-SynchronizationContext 'Gear.Components.ISynchronized.SynchronizationContext')of the specified `synchronizable`(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`) and returns the result

##### Returns

The result of `asyncFunc`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizable | [Gear.Components.ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') | The [ISynchronized](#T-Gear-Components-ISynchronized 'Gear.Components.ISynchronized') |
| asyncFunc | [System.Func{System.Threading.Tasks.Task{\`\`0}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{System.Threading.Tasks.Task{``0}}') | The [Func\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func`1 'System.Func`1')that returns a value |

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TResult | The return type of `asyncFunc` |

<a name='T-Gear-Components-SynchronizedObservableCollection`1'></a>
## SynchronizedObservableCollection\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents a dynamic data collection the operations of which occur on a specific [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')and that provides notifications when items get added, removed, or when the whole list is refreshed

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the collection |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')class using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(collection) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')class that contains elements copied from the specified collection and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection from which the elements are copied |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Threading-SynchronizationContext-'></a>
### #ctor(synchronizationContext) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')class using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(synchronizationContext,collection) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')class that contains elements copied from the specified collection and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection from which the elements are copied |

<a name='P-Gear-Components-SynchronizedObservableCollection`1-CountAsync'></a>
### CountAsync `property`

##### Summary

Gets the number of elements actually contained in the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

<a name='P-Gear-Components-SynchronizedObservableCollection`1-Item-System-Int32-'></a>
### Item `property`

##### Summary

Gets or sets the element at the specified index

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to get or set |

<a name='P-Gear-Components-SynchronizedObservableCollection`1-SynchronizationContext'></a>
### SynchronizationContext `property`

##### Summary

Gets the [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which this object's operations occur

<a name='M-Gear-Components-SynchronizedObservableCollection`1-AddAsync-`0-'></a>
### AddAsync(item) `method`

##### Summary

Adds an object to the end of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [\`0](#T-`0 '`0') | The object to be added to the end of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-ClearAsync'></a>
### ClearAsync() `method`

##### Summary

Removes all elements from the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableCollection`1-ClearItems'></a>
### ClearItems() `method`

##### Summary

Removes all items from the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableCollection`1-ContainsAsync-`0-'></a>
### ContainsAsync(item) `method`

##### Summary

Determines whether an element is in the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Returns

`true`if `item`is found in the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [\`0](#T-`0 '`0') | The object to locate in the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-CopyToAsync-`0[],System-Int32-'></a>
### CopyToAsync(array,index) `method`

##### Summary

Copies the entire [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')to a compatible one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at the specified index of the target array

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [\`0[]](#T-`0[] '`0[]') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1') |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-GetAndRemoveAt-System-Int32-'></a>
### GetAndRemoveAt(index) `method`

##### Summary

Gets the element at the specified index and removes it from the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-GetAndRemoveAtAsync-System-Int32-'></a>
### GetAndRemoveAtAsync(index) `method`

##### Summary

Gets the element at the specified index and removes it from the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-GetItemAsync-System-Int32-'></a>
### GetItemAsync(index) `method`

##### Summary

Gets the element at the specified index

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to get |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-IndexOfAsync-`0-'></a>
### IndexOfAsync(item) `method`

##### Summary

Searches for the specified object and returns the zero-based index of the first occurrence within the entire [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Returns

The zero-based index of the first occurrence of `item`within the entire [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1'), if found; otherwise, -1

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [\`0](#T-`0 '`0') | The object to locate in the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-InsertAsync-System-Int32,`0-'></a>
### InsertAsync(index,item) `method`

##### Summary

Inserts an element into the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `item`should be inserted |
| item | [\`0](#T-`0 '`0') | The object to insert |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-InsertItem-System-Int32,`0-'></a>
### InsertItem(index,item) `method`

##### Summary

Inserts an item into the collection at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `item`should be inserted |
| item | [\`0](#T-`0 '`0') | The object to insert |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-MoveAsync-System-Int32,System-Int32-'></a>
### MoveAsync(oldIndex,newIndex) `method`

##### Summary

Moves the item at the specified index to a new location in the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the location of the item to be moved |
| newIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the new location of the item |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-MoveItem-System-Int32,System-Int32-'></a>
### MoveItem(oldIndex,newIndex) `method`

##### Summary

Moves the item at the specified index to a new location in the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the location of the item to be moved |
| newIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the new location of the item |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-OnCollectionChanged-System-Collections-Specialized-NotifyCollectionChangedEventArgs-'></a>
### OnCollectionChanged(e) `method`

##### Summary

Raises the [](#E-System-Collections-Specialized-INotifyCollectionChanged-CollectionChanged 'System.Collections.Specialized.INotifyCollectionChanged.CollectionChanged')event with the provided arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.Collections.Specialized.NotifyCollectionChangedEventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Specialized.NotifyCollectionChangedEventArgs 'System.Collections.Specialized.NotifyCollectionChangedEventArgs') | Arguments of the event being raised |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-OnGenericCollectionChanged-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0}-'></a>
### OnGenericCollectionChanged(e) `method`

##### Summary

Raises the [](#E-Gear-Components-INotifyGenericCollectionChanged`1-GenericCollectionChanged 'Gear.Components.INotifyGenericCollectionChanged`1.GenericCollectionChanged')event with the provided arguments

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [Gear.Components.NotifyGenericCollectionChangedEventArgs{\`0}](#T-Gear-Components-NotifyGenericCollectionChangedEventArgs{`0} 'Gear.Components.NotifyGenericCollectionChangedEventArgs{`0}') | Arguments of the event being raised |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-RemoveAsync-`0-'></a>
### RemoveAsync(item) `method`

##### Summary

Removes the first occurrence of a specific object from the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Returns

`true`if `item`is successfully removed; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [\`0](#T-`0 '`0') | The object to remove from the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-RemoveAtAsync-System-Int32-'></a>
### RemoveAtAsync(index) `method`

##### Summary

Removes the element at the specified index of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-RemoveItem-System-Int32-'></a>
### RemoveItem(index) `method`

##### Summary

Removes the element at the specified index of the [SynchronizedObservableCollection\`1](#T-Gear-Components-SynchronizedObservableCollection`1 'Gear.Components.SynchronizedObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-Replace-System-Int32,`0-'></a>
### Replace(index,item) `method`

##### Summary

Replaces the item with the specified index with a specified item

##### Returns

The item that was replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the item to be replaced |
| item | [\`0](#T-`0 '`0') | The replacement item |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-ReplaceAsync-System-Int32,`0-'></a>
### ReplaceAsync(index,item) `method`

##### Summary

Replaces the item with the specified index with a specified item

##### Returns

The item that was replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the item to be replaced |
| item | [\`0](#T-`0 '`0') | The replacement item |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-SetItem-System-Int32,`0-'></a>
### SetItem(index,item) `method`

##### Summary

Replaces the element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to replace |
| item | [\`0](#T-`0 '`0') | The new value for the element at the specified index |

<a name='M-Gear-Components-SynchronizedObservableCollection`1-SetItemAsync-System-Int32,`0-'></a>
### SetItemAsync(index,item) `method`

##### Summary

Replaces the element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element to replace |
| item | [\`0](#T-`0 '`0') | The new value for the element at the specified index |

<a name='T-Gear-Components-SynchronizedObservableDictionary`2'></a>
## SynchronizedObservableDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a collection of keys and values the operations of which occur on a specific [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext'), that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of keys in the dictionary |
| TValue | The type of values in the dictionary |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the default initial capacity, uses the default equality comparer for the key type, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(dictionary) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the default equality comparer for the key type, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the default initial capacity, uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1'), and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Int32-'></a>
### #ctor(capacity) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the specified initial capacity, uses the default equality comparer for the key type, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')can contain |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1'), and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2') |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Int32,System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(capacity,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the specified initial capacity, and uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1'), and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')can contain |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext-'></a>
### #ctor(synchronizationContext) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the default initial capacity, uses the default equality comparer for the key type, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(synchronizationContext,dictionary) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(synchronizationContext,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the default initial capacity, uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1'), and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Int32-'></a>
### #ctor(synchronizationContext,capacity) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the specified initial capacity, uses the default equality comparer for the key type, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')can contain |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(synchronizationContext,dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2') |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Int32,System-Collections-Generic-IEqualityComparer{`0}-'></a>
### #ctor(synchronizationContext,capacity,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')class that is empty, has the specified initial capacity, and uses the specified [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1'), and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| capacity | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The initial number of elements that the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')can contain |
| comparer | [System.Collections.Generic.IEqualityComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer 'System.Collections.Generic.IEqualityComparer{`0}') | The [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')implementation to use when comparing keys, or `null`to use the default [EqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.EqualityComparer`1 'System.Collections.Generic.EqualityComparer`1')for the type of the key |

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-Comparer'></a>
### Comparer `property`

##### Summary

Gets the [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')that is used to determine equality of keys for the dictionary

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-ComparerAsync'></a>
### ComparerAsync `property`

##### Summary

Gets the [IEqualityComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEqualityComparer`1 'System.Collections.Generic.IEqualityComparer`1')that is used to determine equality of keys for the dictionary

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-Count'></a>
### Count `property`

##### Summary

Gets the number of elements in the collection

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-CountAsync'></a>
### CountAsync `property`

##### Summary

Gets the number of key-value pairs contained in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-DictionaryIsReadOnly'></a>
### DictionaryIsReadOnly `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')is read-only

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-GenericCollectionIsReadOnly'></a>
### GenericCollectionIsReadOnly `property`

##### Summary

Gets a value indicating whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')is read-only

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-IsCollectionSynchronized'></a>
### IsCollectionSynchronized `property`

##### Summary

Gets a value that indicates whether access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')is synchronized (thread safe)

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-IsFixedSize'></a>
### IsFixedSize `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')has a fixed size

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the value associated with the specified key

##### Returns

The value associated with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the value to get or set |

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-KeysCollection'></a>
### KeysCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the keys of the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-KeysGenericCollection'></a>
### KeysGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-KeysGenericEnumerable'></a>
### KeysGenericEnumerable `property`

##### Summary

Gets a collection containing the keys of the [IReadOnlyDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary`2 'System.Collections.Generic.IReadOnlyDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-SynchronizationContext'></a>
### SynchronizationContext `property`

##### Summary

Gets the [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which this object's operations occur

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-SyncRoot'></a>
### SyncRoot `property`

##### Summary

Gets an object that can be used to synchronize access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-ValuesCollection'></a>
### ValuesCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the values in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-ValuesGenericCollection'></a>
### ValuesGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableDictionary`2-ValuesGenericEnumerable'></a>
### ValuesGenericEnumerable `property`

##### Summary

Gets an enumerable collection that contains the values in the read-only dictionary

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Add-`0,`1-'></a>
### Add(key,value) `method`

##### Summary

Adds the specified key and value to the dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to add |
| value | [\`1](#T-`1 '`1') | The value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Add-System-Object,System-Object-'></a>
### Add(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the key of the element to add |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Add(item) `method`

##### Summary

Adds an item to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to add to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-AddAsync-`0,`1-'></a>
### AddAsync(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The object to use as the key of the element to add |
| value | [\`1](#T-`1 '`1') | The object to use as the value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Clear'></a>
### Clear() `method`

##### Summary

Removes all keys and values from the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ClearAsync'></a>
### ClearAsync() `method`

##### Summary

Removes all keys and values from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Contains-System-Object-'></a>
### Contains(key) `method`

##### Summary

Determines whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains the specified key

##### Returns

`true`if the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key to locate in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Contains(item) `method`

##### Summary

Determines whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')contains a specific value

##### Returns

`true`if `item`is found in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to locate in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key

##### Returns

`true`if the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ContainsKeyAsync-`0-'></a>
### ContainsKeyAsync(key) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ContainsValue-`1-'></a>
### ContainsValue(value) `method`

##### Summary

Determines whether the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')contains a specific value

##### Returns

`true`if the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')contains an element with the specified value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | The value to locate in the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ContainsValueAsync-`1-'></a>
### ContainsValueAsync(value) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified value

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | THe value to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-CopyTo-System-Array,System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32-'></a>
### CopyTo(array,arrayIndex) `method`

##### Summary

Copies the elements of the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Collections.Generic.KeyValuePair{\`0,\`1}[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}[]') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| arrayIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetDictionaryEnumerator'></a>
### GetDictionaryEnumerator() `method`

##### Summary

Returns an [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Returns

An [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetEnumerator'></a>
### GetEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Returns

A [Enumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Dictionary`2.Enumerator 'System.Collections.Generic.Dictionary`2.Enumerator')structure for the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetKeyValuePairEnumerator'></a>
### GetKeyValuePairEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the collection

##### Returns

An enumerator that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetNonGenericEnumerator'></a>
### GetNonGenericEnumerator() `method`

##### Summary

Returns an enumerator that iterates through a collection

##### Returns

An [IEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IEnumerator 'System.Collections.IEnumerator')object that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRange(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRangeAsync(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetValue-System-Object-'></a>
### GetValue(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key, or `null`if the key does not exist

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to get |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-GetValueAsync-`0-'></a>
### GetValueAsync(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to get |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Remove-`0-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

##### Returns

`true`if the element is successfully removed; otherwise, `false`(this method also returns `false`if key was not found in the original [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'))

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Remove-System-Object-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Remove(item) `method`

##### Summary

Removes the first occurrence of a specific object from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Returns

`true`if item was successfully removed from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to remove from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAllAsync(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-RemoveAsync-`0-'></a>
### RemoveAsync(key) `method`

##### Summary

Removes the element with the specified key from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

`true`if the element is successfully removed; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRangeAsync(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(keyValuePairs) `method`

##### Summary

Replaces elements in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(keyValuePairs) `method`

##### Summary

Replaces elements in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Reset'></a>
### Reset() `method`

##### Summary

Reinitializes the hash table used internally by the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### Reset(dictionary) `method`

##### Summary

Reinitializes the hash table used internally by the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ResetAsync'></a>
### ResetAsync() `method`

##### Summary

Reinitializes the hash table used internally by the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### ResetAsync(dictionary) `method`

##### Summary

Reinitializes the hash table used internally by the [SynchronizedObservableDictionary\`2](#T-Gear-Components-SynchronizedObservableDictionary`2 'Gear.Components.SynchronizedObservableDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-SetValue-System-Object,System-Object-'></a>
### SetValue(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to set |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The new value for the element |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-SetValueAsync-`0,`1-'></a>
### SetValueAsync(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to set |
| value | [\`1](#T-`1 '`1') | The element with the specified key |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-TryGetValue-`0-'></a>
### TryGetValue(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key and the value that was found; otherwise, `false`and the default value of `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='M-Gear-Components-SynchronizedObservableDictionary`2-TryGetValueAsync-`0-'></a>
### TryGetValueAsync(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key and the value that was retrieved; otherwise, `false`and the default `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='T-Gear-Components-SynchronizedObservableSortedDictionary`2'></a>
## SynchronizedObservableSortedDictionary\`2 `type`

##### Namespace

Gear.Components

##### Summary

Represents a collection of key/value pairs the operations of which occur on a specific [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext'), that are sorted on the key, that supports bulk operations and notifies listeners of dynamic changes, such as when an item is added and removed or the whole list is cleared

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TKey | The type of the keys in the dictionary |
| TValue | The type of the values in the dictionary |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that is empty, uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that is empty, uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(dictionary) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys, and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2') |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext-'></a>
### #ctor(synchronizationContext) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that is empty, uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(synchronizationContext,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that is empty, uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1}-'></a>
### #ctor(synchronizationContext,dictionary) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the default [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation for the key type, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IDictionary{`0,`1},System-Collections-Generic-IComparer{`0}-'></a>
### #ctor(synchronizationContext,dictionary,comparer) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')class that contains elements copied from the specified [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2'), uses the specified [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to compare keys, and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')whose elements are copied to the new [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2') |
| comparer | [System.Collections.Generic.IComparer{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer 'System.Collections.Generic.IComparer{`0}') | The [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')implementation to use when comparing keys, or `null`to use the default [Comparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.Comparer`1 'System.Collections.Generic.Comparer`1')for the type of the key |

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-Comparer'></a>
### Comparer `property`

##### Summary

Gets the [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')used to order the elements of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-ComparerAsync'></a>
### ComparerAsync `property`

##### Summary

Gets the [IComparer\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IComparer`1 'System.Collections.Generic.IComparer`1')used to order the elements of the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-Count'></a>
### Count `property`

##### Summary

Gets the number of elements in the collection

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-CountAsync'></a>
### CountAsync `property`

##### Summary

Gets the number of key-value pairs contained in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-DictionaryIsReadOnly'></a>
### DictionaryIsReadOnly `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')is read-only

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-GenericCollectionIsReadOnly'></a>
### GenericCollectionIsReadOnly `property`

##### Summary

Gets a value indicating whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')is read-only

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-IsCollectionSynchronized'></a>
### IsCollectionSynchronized `property`

##### Summary

Gets a value that indicates whether access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')is synchronized (thread safe)

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-IsFixedSize'></a>
### IsFixedSize `property`

##### Summary

Gets a value that indicates whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')has a fixed size

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-Item-`0-'></a>
### Item `property`

##### Summary

Gets or sets the value associated with the specified key

##### Returns

The value associated with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the value to get or set |

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-Keys'></a>
### Keys `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysCollection'></a>
### KeysCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the keys of the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysGenericCollection'></a>
### KeysGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the keys of the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-KeysGenericEnumerable'></a>
### KeysGenericEnumerable `property`

##### Summary

Gets a collection containing the keys of the [IReadOnlyDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyDictionary`2 'System.Collections.Generic.IReadOnlyDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-SynchronizationContext'></a>
### SynchronizationContext `property`

##### Summary

Gets the [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which this object's operations occur

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-SyncRoot'></a>
### SyncRoot `property`

##### Summary

Gets an object that can be used to synchronize access to the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-Values'></a>
### Values `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesCollection'></a>
### ValuesCollection `property`

##### Summary

Gets an [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')containing the values in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesGenericCollection'></a>
### ValuesGenericCollection `property`

##### Summary

Gets an [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')containing the values in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')

<a name='P-Gear-Components-SynchronizedObservableSortedDictionary`2-ValuesGenericEnumerable'></a>
### ValuesGenericEnumerable `property`

##### Summary

Gets a collection containing the values in the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-`0,`1-'></a>
### Add(key,value) `method`

##### Summary

Adds the specified key and value to the dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to add |
| value | [\`1](#T-`1 '`1') | The value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-System-Object,System-Object-'></a>
### Add(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the key of the element to add |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object to use as the value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Add-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Add(item) `method`

##### Summary

Adds an item to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to add to the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddAsync-`0,`1-'></a>
### AddAsync(key,value) `method`

##### Summary

Adds an element with the provided key and value to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The object to use as the key of the element to add |
| value | [\`1](#T-`1 '`1') | The object to use as the value of the element to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRange-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRange(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-AddRangeAsync-System-Collections-Generic-IReadOnlyList{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### AddRangeAsync(keyValuePairs) `method`

##### Summary

Adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IReadOnlyList 'System.Collections.Generic.IReadOnlyList{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Clear'></a>
### Clear() `method`

##### Summary

Removes all elements from the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ClearAsync'></a>
### ClearAsync() `method`

##### Summary

Removes all keys and values from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Contains-System-Object-'></a>
### Contains(key) `method`

##### Summary

Determines whether the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains the specified key

##### Returns

`true`if the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')contains an element with the specified key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key to locate in the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Contains-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Contains(item) `method`

##### Summary

Determines whether the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')contains a specific value

##### Returns

`true`if `item`is found in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to locate in the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsKey-`0-'></a>
### ContainsKey(key) `method`

##### Summary

Determines whether the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key

##### Returns

`true`if the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsKeyAsync-`0-'></a>
### ContainsKeyAsync(key) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the key; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsValue-`1-'></a>
### ContainsValue(value) `method`

##### Summary

Determines whether the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')contains an element with the specified value

##### Returns

`true`if the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')contains an element with the specified value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | The value to locate in the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ContainsValueAsync-`1-'></a>
### ContainsValueAsync(value) `method`

##### Summary

Determines whether the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified value

##### Returns

`true`if the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the value; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| value | [\`1](#T-`1 '`1') | THe value to locate in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-CopyTo-System-Array,System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.ICollection 'System.Collections.ICollection')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-CopyTo-System-Collections-Generic-KeyValuePair{`0,`1}[],System-Int32-'></a>
### CopyTo(array,index) `method`

##### Summary

Copies the elements of the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')to an [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array'), starting at a particular [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| array | [System.Collections.Generic.KeyValuePair{\`0,\`1}[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}[]') | The one-dimensional [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')that is the destination of the elements copied from [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')(the [Array](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Array 'System.Array')must have zero-based indexing) |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index in `array`at which copying begins |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetDictionaryEnumerator'></a>
### GetDictionaryEnumerator() `method`

##### Summary

Returns an [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Returns

An [IDictionaryEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionaryEnumerator 'System.Collections.IDictionaryEnumerator')object for the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetEnumerator'></a>
### GetEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')

##### Returns

A [Enumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.SortedDictionary`2.Enumerator 'System.Collections.Generic.SortedDictionary`2.Enumerator')for the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetKeyValuePairEnumerator'></a>
### GetKeyValuePairEnumerator() `method`

##### Summary

Returns an enumerator that iterates through the collection

##### Returns

An enumerator that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetNonGenericEnumerator'></a>
### GetNonGenericEnumerator() `method`

##### Summary

Returns an enumerator that iterates through a collection

##### Returns

An [IEnumerator](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IEnumerator 'System.Collections.IEnumerator')object that can be used to iterate through the collection

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRange(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### GetRangeAsync(keys) `method`

##### Summary

Gets the elements with the specified keys

##### Returns

The elements with the specified keys

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to get |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetValue-System-Object-'></a>
### GetValue(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key, or `null`if the key does not exist

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to get |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-GetValueAsync-`0-'></a>
### GetValueAsync(key) `method`

##### Summary

Gets the element with the specified key

##### Returns

The element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to get |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-`0-'></a>
### Remove(key) `method`

##### Summary

Removes the value with the specified key from the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2')

##### Returns

`true`if the element is successfully found and removed; otherwise, `false`(this method returns false if key is not found in the [ObservableDictionary\`2](#T-Gear-Components-ObservableDictionary`2 'Gear.Components.ObservableDictionary`2'))

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-System-Object-'></a>
### Remove(key) `method`

##### Summary

Removes the element with the specified key from the [IDictionary](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.IDictionary 'System.Collections.IDictionary')object

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Remove-System-Collections-Generic-KeyValuePair{`0,`1}-'></a>
### Remove(item) `method`

##### Summary

Removes the first occurrence of a specific object from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1')

##### Returns

`true`if item was successfully removed from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1'); otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| item | [System.Collections.Generic.KeyValuePair{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.KeyValuePair 'System.Collections.Generic.KeyValuePair{`0,`1}') | The object to remove from the [ICollection\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.ICollection`1 'System.Collections.Generic.ICollection`1') |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAll-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAllAsync-System-Func{`0,`1,System-Boolean}-'></a>
### RemoveAllAsync(predicate) `method`

##### Summary

Removes any elements that satisfy the specified predicate from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The key-value pairs of the elements that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,\`1,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,`1,System.Boolean}') | A predicate that returns `true`when passed the key and value of an element to be removed |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveAsync-`0-'></a>
### RemoveAsync(key) `method`

##### Summary

Removes the element with the specified key from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

`true`if the element is successfully removed; otherwise, `false`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to remove |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRangeAsync(keys) `method`

##### Summary

Removes the elements with any of the specified keys from the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(keyValuePairs) `method`

##### Summary

Replaces elements in the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRange-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRange(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [IRangeDictionary\`2](#T-Gear-Components-IRangeDictionary`2 'Gear.Components.IRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(keyValuePairs) `method`

##### Summary

Replaces elements in the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')with specified elements

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| keyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The replacement key-value pairs |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ReplaceRangeAsync-System-Collections-Generic-IEnumerable{`0},System-Collections-Generic-IEnumerable{System-Collections-Generic-KeyValuePair{`0,`1}}-'></a>
### ReplaceRangeAsync(removeKeys,newKeyValuePairs) `method`

##### Summary

Removes the elements with any of the specified keys from and then adds elements with the provided keys and values to the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')

##### Returns

The keys of the elements that were found and removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| removeKeys | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The keys of the elements to remove |
| newKeyValuePairs | [System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{\`0,\`1}}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.Collections.Generic.KeyValuePair{`0,`1}}') | The key-value pairs to add |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Reset'></a>
### Reset() `method`

##### Summary

Reinitializes the binary search tree used internally by the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-Reset-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### Reset(dictionary) `method`

##### Summary

Reinitializes the binary search tree used internally by the [SynchronizedObservableSortedDictionary\`2](#T-Gear-Components-SynchronizedObservableSortedDictionary`2 'Gear.Components.SynchronizedObservableSortedDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ResetAsync'></a>
### ResetAsync() `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2'), removing all elements

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-ResetAsync-System-Collections-Generic-IDictionary{`0,`1}-'></a>
### ResetAsync(dictionary) `method`

##### Summary

Reinitializes the hash table or binary search tree used internally by the [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')with the elements from the specified dictionary

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| dictionary | [System.Collections.Generic.IDictionary{\`0,\`1}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{`0,`1}') | The dictionary from which to retrieve the initial elements |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-SetValue-System-Object,System-Object-'></a>
### SetValue(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The key of the element to set |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The new value for the element |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-SetValueAsync-`0,`1-'></a>
### SetValueAsync(key,value) `method`

##### Summary

Sets the element with the specified key

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key of the element to set |
| value | [\`1](#T-`1 '`1') | The element with the specified key |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-TryGetValue-`0-'></a>
### TryGetValue(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [IDictionary\`2](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary`2 'System.Collections.Generic.IDictionary`2')contains an element with the specified key and the value that was found; otherwise, `false`and the default value of `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='M-Gear-Components-SynchronizedObservableSortedDictionary`2-TryGetValueAsync-`0-'></a>
### TryGetValueAsync(key) `method`

##### Summary

Gets the value associated with the specified key

##### Returns

`true`if the object that implements [ISynchronizedObservableRangeDictionary\`2](#T-Gear-Components-ISynchronizedObservableRangeDictionary`2 'Gear.Components.ISynchronizedObservableRangeDictionary`2')contains an element with the specified key and the value that was retrieved; otherwise, `false`and the default `TValue`

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| key | [\`0](#T-`0 '`0') | The key the value of which to get |

<a name='T-Gear-Components-SynchronizedRangeObservableCollection`1'></a>
## SynchronizedRangeObservableCollection\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents a dynamic data collection that supports bulk operations and provides notifications when items get added, removed, or when the whole list is refreshed

##### Generic Types

| Name | Description |
| ---- | ----------- |
| T | The type of elements in the collection |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new instance of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')class using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

This constructor has no parameters.

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(collection) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')class that contains elements copied from the specified collection and using [Current](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext.Current 'System.Threading.SynchronizationContext.Current')(or [DefaultSynchronizationContext](#P-Gear-Components-Synchronization-DefaultSynchronizationContext 'Gear.Components.Synchronization.DefaultSynchronizationContext')if that is `null`)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection from which the elements are copied |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Threading-SynchronizationContext-'></a>
### #ctor(synchronizationContext) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')class using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-#ctor-System-Threading-SynchronizationContext,System-Collections-Generic-IEnumerable{`0}-'></a>
### #ctor(synchronizationContext,collection) `constructor`

##### Summary

Initializes a new instance of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')class that contains elements copied from the specified collection and using the specified [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| synchronizationContext | [System.Threading.SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext') | The [SynchronizationContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.SynchronizationContext 'System.Threading.SynchronizationContext')on which to perform all operations |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection from which the elements are copied |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### AddRange(items) `method`

##### Summary

Adds objects to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to be added to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRange-System-Collections-Generic-IList{`0}-'></a>
### AddRange(items) `method`

##### Summary

Adds objects to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to be added to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### AddRangeAsync(items) `method`

##### Summary

Adds objects to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to be added to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-AddRangeAsync-System-Collections-Generic-IList{`0}-'></a>
### AddRangeAsync(items) `method`

##### Summary

Adds objects to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to be added to the end of the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-GetAndRemoveAt-System-Int32-'></a>
### GetAndRemoveAt(index) `method`

##### Summary

Gets the element at the specified index and removes it from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Returns

The element at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index of the element |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-GetRange-System-Int32,System-Int32-'></a>
### GetRange(index,count) `method`

##### Summary

Gets the elements in the range starting at the specified index and of the specified length

##### Returns

The elements in the range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the element at the start of the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of elements in the range |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-GetRangeAsync-System-Int32,System-Int32-'></a>
### GetRangeAsync(index,count) `method`

##### Summary

Gets the elements in the range starting at the specified index and of the specified length

##### Returns

The elements in the range

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the element at the start of the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of elements in the range |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### InsertRange(index,items) `method`

##### Summary

Inserts elements into the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to insert |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRange-System-Int32,System-Collections-Generic-IList{`0}-'></a>
### InsertRange(index,items) `method`

##### Summary

Inserts elements into the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to insert |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRangeAsync-System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### InsertRangeAsync(index,items) `method`

##### Summary

Inserts elements into the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The objects to insert |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-InsertRangeAsync-System-Int32,System-Collections-Generic-IList{`0}-'></a>
### InsertRangeAsync(index,items) `method`

##### Summary

Inserts elements into the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')at the specified index

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index at which `items`should be inserted |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The objects to insert |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-MoveRange-System-Int32,System-Int32,System-Int32-'></a>
### MoveRange(oldStartIndex,newStartIndex,count) `method`

##### Summary

Moves the items at the specified index to a new location in the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the location of the items to be moved |
| newStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the new location of the items |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items to move |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-MoveRangeAsync-System-Int32,System-Int32,System-Int32-'></a>
### MoveRangeAsync(oldStartIndex,newStartIndex,count) `method`

##### Summary

Moves the items at the specified index to a new location in the collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| oldStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the location of the items to be moved |
| newStartIndex | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The zero-based index specifying the new location of the items |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items to move |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveAll-System-Func{`0,System-Boolean}-'></a>
### RemoveAll(predicate) `method`

##### Summary

Removes all object from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')that satisfy the `predicate`

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Boolean}') | A predicate used to determine whether to remove an object from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveAllAsync-System-Func{`0,System-Boolean}-'></a>
### RemoveAllAsync(predicate) `method`

##### Summary

Removes all object from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')that satisfy the `predicate`

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| predicate | [System.Func{\`0,System.Boolean}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Func 'System.Func{`0,System.Boolean}') | A predicate used to determine whether to remove an object from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1') |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRange(items) `method`

##### Summary

Removes the specified items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items to be removed |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Collections-Generic-IList{`0}-'></a>
### RemoveRange(items) `method`

##### Summary

Removes the specified items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The items to be removed |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRange-System-Int32,System-Int32-'></a>
### RemoveRange(index,count) `method`

##### Summary

Removes the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### RemoveRangeAsync(items) `method`

##### Summary

Removes the specified items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The items to be removed |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Collections-Generic-IList{`0}-'></a>
### RemoveRangeAsync(items) `method`

##### Summary

Removes the specified items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Returns

The number of items that were removed

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The items to be removed |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-RemoveRangeAsync-System-Int32,System-Int32-'></a>
### RemoveRangeAsync(index,count) `method`

##### Summary

Removes the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceAll(items) `method`

##### Summary

Replace all items in the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAll-System-Collections-Generic-IList{`0}-'></a>
### ReplaceAll(items) `method`

##### Summary

Replace all items in the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAllAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceAllAsync(items) `method`

##### Summary

Replace all items in the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceAllAsync-System-Collections-Generic-IList{`0}-'></a>
### ReplaceAllAsync(items) `method`

##### Summary

Replace all items in the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| items | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceRange(index,count,collection) `method`

##### Summary

Replaces the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRange-System-Int32,System-Int32,System-Collections-Generic-IList{`0}-'></a>
### ReplaceRange(index,count,list) `method`

##### Summary

Replaces the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified list

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| list | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The list of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRangeAsync-System-Int32,System-Int32,System-Collections-Generic-IEnumerable{`0}-'></a>
### ReplaceRangeAsync(index,count,collection) `method`

##### Summary

Replaces the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified collection

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| collection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ReplaceRangeAsync-System-Int32,System-Int32,System-Collections-Generic-IList{`0}-'></a>
### ReplaceRangeAsync(index,count,list) `method`

##### Summary

Replaces the specified range of items from the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the items in the specified list

##### Returns

The items that were replaced

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| index | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The index of the first item in the range |
| count | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | The number of items in the range |
| list | [System.Collections.Generic.IList{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IList 'System.Collections.Generic.IList{`0}') | The list of replacement items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-Reset-System-Collections-Generic-IEnumerable{`0}-'></a>
### Reset(newCollection) `method`

##### Summary

Resets the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the specified collection of items

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| newCollection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of items |

<a name='M-Gear-Components-SynchronizedRangeObservableCollection`1-ResetAsync-System-Collections-Generic-IEnumerable{`0}-'></a>
### ResetAsync(newCollection) `method`

##### Summary

Resets the [SynchronizedRangeObservableCollection\`1](#T-Gear-Components-SynchronizedRangeObservableCollection`1 'Gear.Components.SynchronizedRangeObservableCollection`1')with the specified collection of items

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| newCollection | [System.Collections.Generic.IEnumerable{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{`0}') | The collection of items |

<a name='T-Gear-Components-TaskResolver'></a>
## TaskResolver `type`

##### Namespace

Gear.Components

##### Summary

Provides consumers of methods that might be asynchronous with means to resolve their return values without concern for their their disposition towards synchrony

<a name='M-Gear-Components-TaskResolver-ResolveAsync-System-Object-'></a>
### ResolveAsync(potentialTask) `method`

##### Summary

Ensures that if a specified object is a [Task](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task 'System.Threading.Tasks.Task'), it is properly awaited and if it is a [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1'), the result is retrieved

##### Returns

The result of the task once it is complete if `potentialTask`is a [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1'); or, `potentialTask`once it is complete if `potentialTask`is a [Task](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task 'System.Threading.Tasks.Task'); otherwise, `potentialTask`(immediately)

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| potentialTask | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object that may be a [Task](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task 'System.Threading.Tasks.Task')or [Task\`1](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Threading.Tasks.Task`1 'System.Threading.Tasks.Task`1') |

<a name='T-Gear-Components-WeakEventHandler'></a>
## WeakEventHandler `type`

##### Namespace

Gear.Components

##### Summary

Represents an event that stores its event handlers with weak references

<a name='M-Gear-Components-WeakEventHandler-#ctor-System-Object-'></a>
### #ctor(sender) `constructor`

##### Summary

Initializes a new instance of the [WeakEventHandler](#T-Gear-Components-WeakEventHandler 'Gear.Components.WeakEventHandler')class

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object sending the event |

<a name='M-Gear-Components-WeakEventHandler-Clear'></a>
### Clear() `method`

##### Summary

Removes all event handlers

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-WeakEventHandler-Raise-System-EventArgs-'></a>
### Raise(e) `method`

##### Summary

Raises the event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [System.EventArgs](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.EventArgs 'System.EventArgs') | The event's arguments |

<a name='M-Gear-Components-WeakEventHandler-Subscribe-System-EventHandler-'></a>
### Subscribe(eventHandler) `method`

##### Summary

Subscribes an event handler

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventHandler | [System.EventHandler](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.EventHandler 'System.EventHandler') | The event handler |

<a name='M-Gear-Components-WeakEventHandler-Unsubscribe-System-EventHandler-'></a>
### Unsubscribe(eventHandler) `method`

##### Summary

Unsubscribes an event handler

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventHandler | [System.EventHandler](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.EventHandler 'System.EventHandler') | The event handler |

<a name='T-Gear-Components-WeakEventHandler`1'></a>
## WeakEventHandler\`1 `type`

##### Namespace

Gear.Components

##### Summary

Represents an event that stores its event handlers with weak references

##### Generic Types

| Name | Description |
| ---- | ----------- |
| TEventArgs | The type of the event's arguments |

<a name='M-Gear-Components-WeakEventHandler`1-#ctor-System-Object-'></a>
### #ctor(sender) `constructor`

##### Summary

Initializes a new instance of the [WeakEventHandler](#T-Gear-Components-WeakEventHandler 'Gear.Components.WeakEventHandler')class

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| sender | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The object sending the event |

<a name='M-Gear-Components-WeakEventHandler`1-Clear'></a>
### Clear() `method`

##### Summary

Removes all event handlers

##### Parameters

This method has no parameters.

<a name='M-Gear-Components-WeakEventHandler`1-Raise-`0-'></a>
### Raise(e) `method`

##### Summary

Raises the event

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| e | [\`0](#T-`0 '`0') | The event's arguments |

<a name='M-Gear-Components-WeakEventHandler`1-Subscribe-System-EventHandler{`0}-'></a>
### Subscribe(eventHandler) `method`

##### Summary

Subscribes an event handler

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventHandler | [System.EventHandler{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.EventHandler 'System.EventHandler{`0}') | The event handler |

<a name='M-Gear-Components-WeakEventHandler`1-Unsubscribe-System-EventHandler{`0}-'></a>
### Unsubscribe(eventHandler) `method`

##### Summary

Unsubscribes an event handler

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| eventHandler | [System.EventHandler{\`0}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.EventHandler 'System.EventHandler{`0}') | The event handler |
