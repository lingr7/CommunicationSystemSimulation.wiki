Started by user ligong
Running as SYSTEM
Building in workspace D:\Program Files\Jenkins\workspace\demo
using credential 316e85df-8d3e-4479-92e0-00baf104667c
Cloning the remote Git repository
Cloning repository git@github.com:lingr7/CommunicationSystemSimulation.git
 > git.exe init D:\Program Files\Jenkins\workspace\demo # timeout=10
Fetching upstream changes from git@github.com:lingr7/CommunicationSystemSimulation.git
 > git.exe --version # timeout=10
using GIT_SSH to set credentials 
 > git.exe fetch --tags --force --progress -- git@github.com:lingr7/CommunicationSystemSimulation.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe config remote.origin.url git@github.com:lingr7/CommunicationSystemSimulation.git # timeout=10
 > git.exe config --add remote.origin.fetch +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe config remote.origin.url git@github.com:lingr7/CommunicationSystemSimulation.git # timeout=10
Fetching upstream changes from git@github.com:lingr7/CommunicationSystemSimulation.git
using GIT_SSH to set credentials 
 > git.exe fetch --tags --force --progress -- git@github.com:lingr7/CommunicationSystemSimulation.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe rev-parse "refs/remotes/origin/master^{commit}" # timeout=10
 > git.exe rev-parse "refs/remotes/origin/origin/master^{commit}" # timeout=10
Checking out Revision 8897d4d7d41c0d9874f01c97c1d32ef6aee89c10 (refs/remotes/origin/master)
 > git.exe config core.sparsecheckout # timeout=10
 > git.exe checkout -f 8897d4d7d41c0d9874f01c97c1d32ef6aee89c10 # timeout=10
Commit message: "Merge pull request #1 from lingr7/addTest"
First time build. Skipping changelog.
Finished: SUCCESS

