## Building on Windows, using QtCreator 4.X and Qt 5.X

1. Open the VirtualPilot.pro in QtCreator
2. Go to the projects tab
3. Uncheck Shadow Build (it is always checked by default when opening a new Qt project)
4. In the Build Steps group, click the Details
5. In Make arguments, type -jX where X is a number that depends on the number of cores you want to use for build (usually 6 or 8)
6. Compile the whole project

## Building on Linux, using QtCreator 4.X and Qt 5.X

The procedure here should be the same as above, but has not been tested yet.

## FAQ

**Q**. **Why can't I build using shadow build?**  
**A**. The project has dependencies on submodules, i.e quick3d and qt-plus. When those are finished building, the resulting library (.dll or .so) is copied to the bin folder of VirtualPilot. This copy does not work with shadow build, I did not take the time to understand why and fix it yet. But it is just a matter of using the correct paths...
