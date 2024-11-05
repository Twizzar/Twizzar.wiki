# Solution Events

There are different approaches to capturing events related to the Solution:

## 1. [SolutionEvents](https://docs.microsoft.com/en-us/dotnet/api/envdte.solutionevents?view=visualstudiosdk-2019) Class

```csharp
var dte2 = ServiceProvider.GlobalProvider.GetService(typeof(DTE)) as DTE2;
dte2.Events.SolutionEvents.ProjectAdded += project =>
    Debug.WriteLine($"{project.Name} added");
```

However, all these events are documented as Microsoft Internal Use Only.

## 2. [IVsSolutionEvents](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.shell.interop.ivssolutionevents?view=visualstudiosdk-2019)

An alternative is the `IVsSolutionEvents` interface. When a class we create implements this interface and is registered, the corresponding methods of our class will be called.

To register our class, we can use the [IVsSolution](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.shell.interop.ivssolution?view=visualstudiosdk-2019) service.

```csharp
var vsSolution = Package.GetGlobalService(typeof(SVsSolution)) as IVsSolution;
vsSolution.AdviseSolutionEvents(this, out var pwdCookie);
```

We can unregister our class with the following code:

```csharp
vsSolution.UnadviseSolutionEvents(pwdCookie);
```

A complete implementation could look like this:

```csharp
using System;
using Microsoft.VisualStudio.Shell;
using Microsoft.VisualStudio.Shell.Interop;
using static Microsoft.VisualStudio.VSConstants;
using Task = System.Threading.Tasks.Task;

public class SolutionEvents : IVsSolutionEvents, IDisposable
{
    private readonly uint _pwdCookie;
    private readonly IVsSolution _vsSolution;

    public SolutionEvents()
    {
        ThreadHelper.ThrowIfNotOnUIThread();

        this._vsSolution = Package.GetGlobalService(typeof(SVsSolution)) as IVsSolution;
        this._vsSolution.AdviseSolutionEvents(this, out this._pwdCookie);
    }

    public void Dispose()
    {
        this.ReleaseUnmanagedResourcesAsync().ConfigureAwait(false);
        GC.SuppressFinalize(this);
    }

    public int OnAfterOpenProject(IVsHierarchy pHierarchy, int fAdded) =>
        S_OK;

    public int OnQueryCloseProject(IVsHierarchy pHierarchy, int fRemoving, ref int pfCancel) =>
        S_OK;

    public int OnBeforeCloseProject(IVsHierarchy pHierarchy, int fRemoved) =>
        S_OK;

    public int OnAfterLoadProject(IVsHierarchy pStubHierarchy, IVsHierarchy pRealHierarchy) =>
        S_OK;

    public int OnQueryUnloadProject(IVsHierarchy pRealHierarchy, ref int pfCancel) =>
        S_OK;

    public int OnBeforeUnloadProject(IVsHierarchy pRealHierarchy, IVsHierarchy pStubHierarchy) =>
        S_OK;

    public int OnAfterOpenSolution(object pUnkReserved, int fNewSolution) =>
        S_OK;

    public int OnQueryCloseSolution(object pUnkReserved, ref int pfCancel) =>
        S_OK;

    public int OnBeforeCloseSolution(object pUnkReserved)
    {
        this.Dispose();
        return S_OK;
    }

    public int OnAfterCloseSolution(object pUnkReserved) =>
        S_OK;

    private async Task ReleaseUnmanagedResourcesAsync()
    {
        await ThreadHelper.JoinableTaskFactory.SwitchToMainThreadAsync();
        this._vsSolution.UnadviseSolutionEvents(this._pwdCookie);
    }
}
```

# Project Events

Unfortunately, I haven't found an equivalent to `IVsSolutionEvents` for project events. The only possibility I've found are the internal only methods:

```csharp
var dte2 = ServiceProvider.GlobalProvider.GetService(typeof(DTE)) as DTE2;

foreach (var solutionProject in dte2.Solution.GetAllProjects())
{
    if (!(solutionProject.Object is VSProject vsProject))
    {
        continue;
    }

    vsProject.Events.ReferencesEvents.ReferenceAdded += reference =>
        Debug.WriteLine($"{reference.Name} added to project {vsProject.Project.Name}");
}
```

Where `GetAllProjects` is an extension method:

```csharp
public static IEnumerable<T> SafeCast<T>(this IEnumerable self)
{
    foreach (var o in self)
    {
        if (o is T t)
        {
            yield return t;
        }
    }
}

public static IEnumerable<Project> GetAllProjects(this Solution solution)
{
    var projects = solution?.Projects?.SafeCast<Project>();
    if (projects == null)
    {
        return Enumerable.Empty<Project>();
    }

    var projectsList = projects.ToList();

    return projectsList
                .SelectMany(
                    project => project.ProjectItems.SafeCast<ProjectItem>()
                        .Select(item => item.SubProject))
                .Concat(projectsList)
                .Where(project => project != null);
}
```
