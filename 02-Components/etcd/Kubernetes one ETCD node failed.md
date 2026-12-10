
1. [[verify that the remaining two members are healthy]] and that the cluster still has quorum.
2. [[Remove the failed member]]
	1. **Important:** A two-member cluster has no failure tolerance. If either remaining member fails, quorum is lost.
	2. Therefore, minimize the time spent in this state.
3. [[Prepare the replacement node]]
4. 