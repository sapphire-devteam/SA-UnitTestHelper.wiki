After deploying is finally the time to **run** our _ctests_:

```
# ctest must be triggered in the built folder.
cd Build/Ninja/Debug

# Execute ctests.
ctest -C Debug -V
```

## Examples
Deploy and test **commands** can be found in _Examples/DeployAndTest.sh_ and _Examples/DeployAndTest.bat_.