The whole logic of the candidate will be explained deliberately here. But there is a little difference between what is here and what is in the code.
```
Candidates:
State.role=candidate;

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
		 pass
		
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
		//If the response is for the RequestVote  RPC sent by the server when it was the candidate in previous term, what will you do?
		//Is it necessary to check Arguments.term with State.currentTerm ？
		"and then to compare the current term with the term you sent in your original RPC. If the two are different, drop the reply and return. Only if the two terms are the same should you continue processing the reply." "from  <https://thesquareplanet.com/blog/students-guide-to-raft/> "
		
		If State.currentTerm != RPC.Arguments.term :
			Drop RPC;
		Else:
			Candidate在Cold,new下处理RequestVote RPC的逻辑：
			
			If RPC.Results.voteGranted == True:
				//add the count of servers who votes this candidate
				State.VoteMeCount++;
		

If RPC request is AppendEntries RPC:
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	"If AppendEntries RPC received from new leader: convert to
	Follower"
	"While waiting for votes, a candidate may receive an
	AppendEntries RPC from another server claiming to be
	leader. If the leader’s term (included in its RPC) is at least
	as large as the candidate’s current term, then the candidate
	recognizes the leader as legitimate and returns to follower
	state."
	If RPC.Arguments.term >= State.currentTerm:
		currentTerm = RPC.Results.term;
		Convert To follower;
		votedFor = null;
		State.role=follower;
		Reset election timer;
	Else:
		"1. Reply false if term < currentTerm (§5.1)"
		//if the leader'term is less than State.currentTerm, reply false.
		RPC.Results.term = State.currentTerm;
		RPC.Results.sucess = false;
		Reply RPC;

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
		Drop RPC;
	Else:
		//When it was the leader, it sent AppendEntries RPC.
		//Now, it receives a response.
		Drop RPC;

//InstallSnapshot RPC is different from AppendEntries and RequestVote.
If RPC request is InstallSnapshot RPC:
	"If RPC request or response contains term T > currentTerm:
		set currentTerm = T, convert to follower (§5.1)"
	If RPC.Arguments.term >= State.currentTerm:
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

If RPC response is InstallSnapshot RPC:
	If RPC.arguments.term != State.currentTerm:
		Drop the stale RPC response;
	
	//When it was the leader, it sent AppendEntries RPC.
	//Now, it receives a response.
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
		Drop RPC response;


"If votes received from majority of servers: become leader"
Candidate在Cold,new下确认获得majority投票的逻辑:

If State.VoteMeCount >= the majority:
	State.role=leader;
	Convert to the leader;
	Running the logic of the leader;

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
		
//===========================================================================================================
"On conversion to candidate, start election:
• Increment currentTerm
• Vote for self
• Reset election timer
• Send RequestVote RPCs to all other servers"
On_conversion_to_candidate():
	State.currentTerm++;
	State.votedFor=self;
	Reset election timer;
	Send RequestVote RPCs to all other servers;

//===========================================================================================================
ElectionTimer_TimeOut(){
	"If election timeout elapses: start new election"
	"A candidate wins an election if it receives votes from a majority of 
	The servers in the full cluster for the same term."
	"Each candidate restarts its randomized election timeout at the start 
	of an election, and it waits for that timeout to elapse before starting the
	next election"
	If State.VoteMeCount < the majority:
		Start new election;
		On_conversion_to_candidate():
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