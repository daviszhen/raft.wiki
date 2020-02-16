Although, gathering logic pieces from the paper and other materials costs me too much time. But, I benefit from the process. The whole logic of the follower will be explained deliberately here. But there is a little difference between what is here and what is in the code.
```
Followers:
	The State holds all variables of the server.
	
	State.role=follower;

	If RPC request is RequestVote RPC:
		RPC.Results.term = currentTerm;
		
		"If RPC request or response contains term T > currentTerm:
			set currentTerm = T, convert to follower (§5.1)"
		If RPC.Arguments.term > State.currentTerm:
			currentTerm = RPC.Arguments.term;
			Convert To follower;
			votedFor = null;
			State.role=follower;
			Return;
	
		"1. Reply false if term < currentTerm (§5.1)"
		Elif RPC.Arguments.term < State.currentTerm:
			RPC.Results.voteGranted = false;
			Reply RPC ;
		
		Elif RPC.Arguments.term == State.currentTerm:
			 pass;
			
		"2. If votedFor is null or candidateId, and candidate’s log is at
		least as up-to-date as receiver’s log, grant vote (§5.2, §5.4)"
		If ( State.votedFor ==NULL or State.votedFor == RPC.Arguments.candidateId ) and ( not MyLogIsNewer(RPC.Arguments) ):
			RPC.Results.voteGranted = true;
			State.votedFor = RPC.Arguments.candidateId;
			Reset election timer;
		Else:
			RPC.Results.voteGranted = false;
		Reply RPC;
		
	If RPC response is for RequestVote RPC:
		
		If RPC.arguments.term != State.currentTerm:
			Drop the stale RPC response;
			
		//When the server is a candidate, it sent RequestVote RPC.
		//Now, it receives a response.
		"If RPC request or response contains term T > currentTerm:
			set currentTerm = T, convert to follower (§5.1)"
		If RPC.Results.term > State.currentTerm:
			currentTerm = RPC.Results.term;
			Convert To follower;
			votedFor = null;
			State.role=follower;
			Return ;
		Elif RPC.Results.term < State.currentTerm:
			Drop RPC response;
		Else:
			Drop RPC response;
	
	If RPC request is AppendEntries RPC:
		"If RPC request or response contains term T > currentTerm:
			set currentTerm = T, convert to follower (§5.1)"
		If RPC.Arguments.term > State.currentTerm:
			currentTerm = RPC.Arguments.term;
			Convert To follower;
			votedFor = null;
			State.role=follower;
			Reset election timer;
			Return ;
		Elif RPC.Arguments.term < State.currentTerm:
			"1. Reply false if term < currentTerm (§5.1)"
			//It means the leader's term is less than state.currentTerm and replys false.
			RPC.Results.term = State.currentTerm;
			RPC.Results.sucess = false;
			Reply RPC;
		Else:
			Reset election timer;
			RPC.Results.term = State.currentTerm;
			2. Reply false if log doesn’t contain an entry at prevLogIndex
			whose term matches prevLogTerm (§5.3)
				"If you get an AppendEntries RPC with a prevLogIndex that points beyond the end of your log, you should handle it the same as if you did have that entry but the term did not match (i.e., reply false)." "from  <https://thesquareplanet.com/blog/students-guide-to-raft/>" 
				
				//backtracking optimization
				"If a follower does not have prevLogIndex in its log, it should return with conflictIndex = len(log) and conflictTerm = None. " "from <https://thesquareplanet.com/blog/students-guide-to-raft/> "
				
				RPC.Results.success = false;
				Reply RPC;
				
			3. If an existing entry conflicts with a new one (same index
			but different terms), delete the existing entry and all that
			follow it (§5.3)
				"The if here is crucial. If the follower has all the entries the leader sent, the follower MUST NOT truncate its log. Any elements following the entries sent by the leader MUST be kept. This is because we could be receiving an outdated AppendEntries RPC from the leader, and truncating the log would mean “taking back” entries that we may have already told the leader that we have in our log." "from  <https://thesquareplanet.com/blog/students-guide-to-raft/> "
				
				//backtracking optimization
				"If a follower does have prevLogIndex in its log, but the term does not match, it should return conflictTerm = log[prevLogIndex].Term, and then search its log for the first index whose entry has term equal to conflictTerm. " "from <https://thesquareplanet.com/blog/students-guide-to-raft/> " 
				
				
			4. Append any new entries not already in the log.
			
			Follower配置修改逻辑：
			
			5.If RPC.Arguments.leaderCommit > State.commitIndex:
				"Notes：index of last new entry must be the index of the last new entry. But it may be different from len(State.Log)-1"
				nextCommitIndex = min(State.commitIndex, index of last new entry);
				State.commitIndex = max(State.commitIndex, nextCommitIndex);
				
			RPC.Results.success = true;
			Reply RPC;
			
			
	If RPC response is AppendEntries RPC:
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
			Return;
		Elif RPC.Results.term < State.currentTerm:
			Drop RPC response; 
		Else:
			Drop RPC response;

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
			Return;
		Elif RPC.Arguments.term < State.currentTerm:
			"1. Reply false if term < currentTerm (§5.1)"
			//It means the leader'term is less than State.currentTerm.
			RPC.Results.term = State.currentTerm;
			Reply RPC;
		Else:
			Reset election timer;
			RPC.Results.term = State.currentTerm;
			
			"2. Create new snapshot file if first chunk (offset is 0)"
			If RPC.Arguments.offset == 0:
				Snapshot_file = create new snapshot_file;
			
			"3. Write data into snapshot file at given offset"
			Wrote RPC.Arguments.data into snapshot_file at the offset;
			
			"4. Reply and wait for more data chunks if done is false"
			If RPC.Arguments.done == false:
				Reply RPC;
			
			"5. Save snapshot file, discard any existing or partial snapshot
			with a smaller index"
			Close(snapshot_file);
			If existing or partial snapshot that snapshot.lastIncludedIndex < RPC.Arguments.lastIncludedIndex:
				Discard existing or partial snapshot;
			
			
			"Q: How does the processing of InstallSnapshot RPC handle reordering, when the
check at step 6 references log entries that have been compacted? Specifically,
shouldn't Figure 13 include: 1.5: If lastIncludedIndex < commitIndex, return
immediately.  or alternatively 1.5: If there is already a snapshot and
lastIncludedIndex < currentSnapshot.lastIncludedIndex, return immediately.
			A: I agree -- for Lab 3B the InstallSnapshot RPC handler must reject stale
snapshots. I don't know why Figure 13 doesn't include this test; perhaps
the authors' RPC system is better about order than ours. Or perhaps the
authors intend that we generalize step 6 in Figure 13 to cover this case."
			" from <https://pdos.csail.mit.edu/6.824/papers/raft2-faq.txt> "
			
			"Q: What happens when the leader sends me an InstallSnapshot command that
is for a prefix of my log, but I've already undergone log compaction
and my snapshot is ahead? Is it safe to assume that my snapshot that
is further forward subsumes the smaller snapshot?
			A: Yes, it is correct for the recipient to ignore an InstallSnapshot if the
recipient is already ahead of that snapshot. This case can arise in Lab
3, for example if the RPC system delivers RPCs out of order."
			"from <https://pdos.csail.mit.edu/6.824/papers/raft2-faq.txt> "
			
			
			If RPC.Arguments.lastIncludedIndex <= State.lastIncludedIndex:
				Drop snapshot_file;
			
			
			"6. If existing log entry has same index and term as snapshot’s
			last included entry, retain log entries following it and reply"
			If (State.Log[RPC.Arguments.lastIncludedIndex].Index == RPC.Arguments.lastIncludedIndex &&
					State.Log[RPC.Arguments.lastIncludedIndex].Term == RPC.Arguments.lastIncludedTerm):
				Drop State.Log[All <= RPC.Arguments.lastIncludedIndex] ;
				Retain  State.Log[RPC.Arguments.lastIncludedIndex < All];
			
			"7. Discard the entire log"
			Else:
				Drop State.Log[All];
			
			"8. Reset state machine using snapshot contents (and load
			snapshot’s cluster configuration)"
				//recover snapshot file into the snapshot
				Snapshot_file => snapshot;
				
				If snapshot.lastIncludedIndex <= State.lastIncludeIndex:
					Drop snapshot;
				
				//install snapshot
				State.lastIncludedIndex = snapshot.lastIncludedIndex;
				State.lastIncludedTerm = snapshot.lastIncludedTerm;
				//update the index of log;
				State.commitIndex = max(State.commitIndex, State.lastIncludedIndex);
				State.lastApplied = max(State.lastApplied, State.lastIncludedIndex);
				
				//transfer snapshot.stateMachineStates to the kvserver, recover the state machine.
				//but it will update the lastApplied. The kvserver should handle this.
				Apply snapshot.stateMachineStates to state machine;
			
			9，Reply RPC;
			
	
	If RPC response is InstallSnapshot RPC:
		If RPC.arguments.term != State.currentTerm:
			Drop the stale RPC response;
	
		//When the server was the leader, it sent InstallSnapshot RPC.
		//Now, it receives a response.
		"If RPC request or response contains erm T > currentTerm:
			set currentTerm = T, convert to follower (§5.1)"
		If RPC.Results.term > State.currentTerm:  
			currentTerm = RPC.Results.term;
			Convert To follower;
			votedFor = null;
			State.role=follower;
			Return;
		Elif RPC.Results.term < State.currentTerm:
			Drop RPC response; 
		Else:
			Drop RPC response;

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

//==============================================================================================================
ElectionTimer_TimeOut(){
	
	"If election timeout elapses without receiving AppendEntries
	RPC from current leader or granting vote to candidate:
	convert to candidate"
	If state.role == Follower && (receiving no AppendEntries RPC from current leader or State.votedFor == null):
		convert to candidate
		State.role=candidate;
	
	elseIf state.role == Candidate && (stete.VoteMeCount < the majority):
		convert to candidate
		State.role=candidate; 
}

//============================================================================================================
HeartbeatTimer_timeout(){
	If state.role == Leader:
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