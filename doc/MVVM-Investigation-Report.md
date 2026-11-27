# SharpDevelop MVVM Investigation Report

**Investigation date:** 2026-11-27  
**Repository:** `NTLDR2/SharpDevelop`

## Executive summary

SharpDevelop does **not** appear to use a third-party MVVM framework such as Caliburn.Micro, Prism, MVVM Light, ReactiveUI, or CommunityToolkit.Mvvm.

The codebase does use **custom MVVM-style patterns** in some modules (especially add-ins), but MVVM is **not a single, unified architecture across the entire IDE**.

## Findings

### 1) No evidence of external MVVM frameworks

A repository-wide search for common framework identifiers (`Caliburn`, `Prism`, `MvvmLight`, `ReactiveUI`, `CommunityToolkit.Mvvm`) returned no matches.

### 2) In-house MVVM infrastructure exists in specific subsystems

The AddInManager2 add-in implements local MVVM primitives and usage:

- Custom model base implementing change notification:  
  `src/AddIns/Misc/AddInManager2/Project/Src/Model/Model.cs`
- Custom command implementation (`ICommand`):  
  `src/AddIns/Misc/AddInManager2/Project/Src/DelegateCommand.cs`
- ViewModels deriving from local base and creating commands:  
  `src/AddIns/Misc/AddInManager2/Project/Src/ViewModel/AddInsViewModelBase.cs`
- XAML View-to-ViewModel binding via `DataContext` and command bindings:  
  `src/AddIns/Misc/AddInManager2/Project/Src/View/AddInManagerView.xaml`  
  `src/AddIns/Misc/AddInManager2/Project/Src/View/AddInsView.xaml`

PackageManagement add-in similarly defines and uses its own MVVM base/command types:

- `src/AddIns/Misc/PackageManagement/Project/Src/ViewModelBase.cs`
- `src/AddIns/Misc/PackageManagement/Project/Src/DelegateCommand.cs`
- Multiple local viewmodels derive from `ViewModelBase<TModel>` (e.g. `PackageViewModel`, `ManagePackagesViewModel`, etc.).

### 3) Mixed UI architecture across SharpDevelop

Some areas are MVVM-like; others remain code-behind/event-handler based. Example:

- `src/AddIns/Misc/StartPage/Project/Src/RecentProjectsControl.xaml.cs` directly wires click/key handlers and view logic in code-behind.

## Conclusion

SharpDevelop does **not** use a framework like Caliburn.Micro.  
It uses **module-local, custom MVVM implementations** in parts of the codebase, alongside non-MVVM UI patterns elsewhere.
