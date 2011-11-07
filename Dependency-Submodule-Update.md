13:21 < Pforce> ah you didnt update the git submodule prolly
13:21 < antont> no, didn't know what was needed even
13:21 < Pforce> cd deps/vs2008
13:22 < Pforce> git fetch origin
13:22 < Pforce> git checkout <commitid>
13:22 < Pforce> cd ../..
13:22 < Pforce> git status to check its proper
13:22 < Pforce> git commit -a -m "deps 2008: update to latest"
13:22 < Pforce> puuuuuush
