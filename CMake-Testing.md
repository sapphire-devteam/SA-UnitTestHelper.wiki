After deploying is finally the time to **run** our _ctests_:

```
# ctest must be triggered in the built folder.
cd Build/Ninja/Debug

# Execute ctests.
ctest -C Debug -V
```

# More Examples
Deploy and test **commands** can be found in [DeployAndTest.sh](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.sh) and [DeployAndTest.bat](https://github.com/sapphire-devteam/SA-UnitTestHelper/blob/main/Examples/DeployAndTest.bat).