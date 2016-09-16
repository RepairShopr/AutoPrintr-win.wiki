1. Set new version number (first 3 numbers from left) in 2 files: `AutoPrintr/Properties/AssemblyInfo.cs` and `AutoPrintr-win/AutoPrintrService/Properties/AssemblyInfo.cs`.
2. Build project
3. Create new release in GitHub releases tab
4. For versions before 1.0.1: Set release tag and release name same as programm version `X.X.X` (OR IT WILL CRASH, UNTIL v1.0.1+)
5. 2. Set release tag same as programm version `X.X.X`, release name can be any
6. Add full description for release
7. Attach files:
  * `AutoPrintr_install.exe`
  * `AutoPrintr_install.zip` (Used update feature)
  * `AutoPrintr_install.7z` (Optional)
8. Save release as draft.
9. Check if all correct.
10. Publish release.

When user run AutoPrintr - it will check update and suggest user to update AutoPrintr to newer version. AutoPrintr will show to user version number, release name, release description.