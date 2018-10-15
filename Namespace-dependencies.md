Namespace dependencies are now as follows:
- `Targeting`, `Clock`, and `Combat` have no internal dependencies
- `Operations` depend on `Targeting` and `Combat`
- `Actions` depend on `Operations`, `Targeting`*, and `Clock`
- `Skills` depend on `Actions`, `Operations`, and `Targeting`
- `Decisions` depend on `Actions`, `Skills`, and `Targeting` (`IAIHistoryState` depends on `IClockSynchronized`*, I'm not sure why)
- `Entities` can depend on `Components`, but `Components` should not depend on `Entities`
- Some interfaces in `Decisions` depend on `View` for purposes of extending the interfaces
- `View` should only depend on `Components`
- `Presenter` basically depends on everything else

\* Can probably be removed