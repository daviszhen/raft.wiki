The whole logic of the leader will be explained deliberately here. But there is a little difference between what is here and what is in the code.
```
Leader:
State.role=leader;

If RPC request is RequestVote RPC:
	RPC.Results.term = currentTerm;
	
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Arguments.term > State.currentTerm:
		currentTerm = RPC.Arguments.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
	
	"1. Reply false if term < currentTerm (§5.1)"
	Elif RPC.Arguments.term < State.currentTerm:
		RPC.Results.voteGranted = false;
		
	Elif RPC.Arguments.term == State.currentTerm:
		 pass;
		
	//There are two leaders in the same configuration. It means something is wrong.
	"2. If votedFor is null or candidateId, and candidate’s log is at
	least as up-to-date as receiver’s log, grant vote (§5.2, §5.4)"
	If ( State.votedFor ==NULL or State.votedFor == RPC.Arguments.candidateId ) and ( not MyLogIsNewer(RPC.Arguments) ):
		RPC.Results.voteGranted = true;
		State.votedFor = RPC.Arguments.candidateId;
		Reset election timer;
	Else:
		RPC.Results.voteGranted = false;
	Reply RPC;

If RPC response is RequestVote RPC:
	If RPC.arguments.term != State.currentTerm:
		Drop the stale RPC response;
	
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Results.term > State.currentTerm:
		currentTerm = RPC.Results.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
	Elif RPC.Results.term < State.currentTerm:
		Drop RPC;
	Else:
		//The server has been the leader. It does not need votes any more.
		Drop RPC;
	
If RPC request is AppendEntries RPC:
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Arguments.term > State.currentTerm:
		currentTerm = RPC.Arguments.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
		Reset election timer;
	Elif RPC.Arguments.term < State.currentTerm:
		"1. Reply false if term < currentTerm (§5.1)"
		RPC.Results.term = State.currentTerm;
		RPC.Results.sucess = false;
		Reply RPC;
	Else:
		//There is another leader in the configuration. Two solutions:
		//First. Reply false;
			RPC.Results.term = State.currentTerm;
			RPC.Results.sucess = false;
			Reply RPC;
		//Second.Convert to the follower;
			Convert To follower;
			votedFor = null;
			State.role=follower;Reset election timer;
		
		
If RPC response is AppendEntries RPC:
	If RPC.arguments.term != State.currentTerm:
		Drop the stale RPC response;

	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Results.term > State.currentTerm:  
		currentTerm = RPC.Results.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
	Elif RPC.Results.term < State.currentTerm:  
		//When the server is the leader, it sent AppendEntries RPC.
		//Now, it received a response.
		Drop RPC;
	elIf RPC.Results.succss == true:
		Update State.nextIndex[A follower] and State.matchIndex[A follower];
		"Instead, the correct thing to do is update matchIndex to be prevLogIndex + len(entries[]) from the arguments you sent in the RPC originally." "from <https://thesquareplanet.com/blog/students-guide-to-raft/> "
		/*
		Due to the disorder and delay of RPC replies or other reasons, the values of state.matchingindex [a follower] and state.nextindex [a follower] may decrease although it is logical. However, in order to synchronize the follower with the leader as soon as possible, when decreasing happens, the matchindex and nextindex will not be updated.
		*/
		Next=RPC.Arguments.prevLogIndex+len(RPC.Arguments.entries[]);
		State.matchingIndex[A follower]=max(State.matchingIndex[A follower], next);
		State.nextIndex[A follower] = max(State.nextIndex[A follower],State.matchingIndex[A follower]+1);
		
		Peer的CatchUp的逻辑:
		
	Else if log inconsistency:
		/*
		RPC.Arguments.prevlogindex may be sent in the leader's heartbeat. Its value may be the last index of state.log. 
		It may be wrong to update state.nextindex [a follower] with it.
		Therefore, set RPC.Arguments.prevlogindex = state.nextindex [a follower] - 1 and the entries is empty in heartbeat.
		*/
		Decement State.nextIndex[A follower] and retry;
			After a rejection, the leader decrements nextIndex and retries the
		
		//backtracking optimization
		"Upon receiving a conflict response, the leader should first search its log for conflictTerm. If it finds an entry in its log with that term, it should set nextIndex to be the one beyond the index of the last entry in that term in its log.
		If it does not find an entry with that term, it should set nextIndex = conflictIndex." "from <https://thesquareplanet.com/blog/students-guide-to-raft/> "
		
		/*
		Due to the disorder and delay of RPC replies or other reasons, the values of state.nextIndex [a follower] may increase although it is logical.
		However, to synchronize the follower with the leader as soon as possible, when increasing happens, the nextindex will not be updated.
		*/

//InstallSnapshot RPC is different from AppendEntries and RequestVote.
If RPC request is InstallSnapshot RPC:
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Arguments.term > State.currentTerm:
		currentTerm = RPC.Arguments.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
		Reset election timer;
	Elif RPC.Arguments.term < State.currentTerm:
		"1. Reply false if term < currentTerm (§5.1)"
		//if the leader'term is less than State.currentTerm, reply false.
		RPC.Results.term = State.currentTerm;
		Reply RPC;
	Else:
		Convert To follower;
		votedFor = null;
		State.role=follower;
		Reset election timer;
		
		
If RPC response is InstallSnapshot RPC:
	If RPC.arguments.term != State.currentTerm:
		Drop the stale RPC response;
	
	"If RPC request or response contains erm T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Results.term > State.currentTerm:  
		currentTerm = RPC.Results.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
	Elif RPC.Results.term < State.currentTerm:
		Drop RPC response; 
	Else:
		//There only one chunk in RPC currently.
		//Get a response from a follower.
		State.matchIndex[A follower] = max(State.matchIndex[A follower], RPC.Arguments.lastIncludedIndex);
		State.nextIndex[A follower] = max(State.nextIndex[A follower], State.matchIndex[A follower]+1);

If  State.nextIndex[A follower] <= State.lastIncluedIndex:
	Send InstallSnapshot RPC{
		Term = State.currentTerm,
		leaderId = State.me,
		lastIncludedIndex = State.lastIncludedIndex,
		lastIncludedTerm = State.lastIncludedTerm,
		Offset = 0,
		Data = [….]
		Done = true
	};

ElseIf last log index >= State.nextIndex[A follower]:
	Send AppendEntries RPC with log entries starting at State.nextIndex[A follower];
			
If there exists an N such that N > State.commitIndex, a majority of State.matchIndex[i] >= N,and State.log[N].term == State.currentTerm:
	Set commitIndex = N;
		A log entry is committed once the leader
		that created the entry has replicated it on a majority
		the servers (e.g., entry 7 in Figure
		
		Only log entries from the leader’s current
		term are committed by counting replicas; once an entry


If State.commitIndex > State.lastApplied: //$5.3
	State.lastApplied++;
	Apply State.log[State.lastApplied] to state machine;


If get stateMachineStates from the kvserver:
	//create snapshot
	Snapshot{
		lastIncludedIndex = stateMachineStates.lastAppliedIndex;
		lastIncludedTerm = stateMachineStates.lastAppliedTerm;
		stateMachineState = stateMachineStates;
	};

	//install the snapshot
	If snapshot.lastIncludedIndex > State.lastIncludedIndex:
		//install it
		State.lastIncludedIndex = snapshot.lastIncludedIndex;
		State.lastIncludedTerm = snapshot.lastIncludedTerm;
		//update the index of the log
		State.commitIndex = max(State.commitIndex, State.lastIncludedIndex);
		State.lastApplied = max(State.lastApplied, State.lastIncludedIndex);

//================================================================================================
"Upon election: send initial empty AppendEntries RPCs
(heartbeat) to each server;"
Upon_election(){
	Send an initial heartbeat to each server;
	
	//For the modification for the configuration. Proposed solution:
	Append a no-op entry in its log;
}

//================================================================================================
"repeat during idle periods to
prevent election timeouts (§5.2)"
HeartbeatTimer_timeout(){
	Send heartbeat(AppendEntries RPC without entries) to peers;
}

//===========================================================================================================

"Raft determines which of two logs is more up-to-date
by comparing the index and term of the last entries in the
logs. If the logs have last entries with different terms, then
the log with the later term is more up-to-date. If the logs
end with the same term, then whichever log is longer is
more up-to-date." "from section 5.4.1 in the paper"

MyLogIsNewer(RPC.Arguments){
	If(State.log[-1].term > RPC.Arguments.lastLogTerm):
		Return true;
	Else if(State.log[-1].term == RPC.Arguments.lastLogTerm && State.log.length > RPC.Arguments.lastLogIndex+1){
		Return true;
	}
	Return false;
}

```