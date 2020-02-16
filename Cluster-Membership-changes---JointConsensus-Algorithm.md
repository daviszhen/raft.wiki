结合[论文](https://raft.github.io/raft.pdf)，[LogCabin项目](https://github.com/logcabin/logcabin)和[braft项目](https://github.com/baidu/braft)等，整理出的逻辑。
目前还没有实现为代码。

Table of Contents
- JointConsensus Configuration状态转换
- leader配置修改逻辑
- Follower配置修改逻辑
- Peer的CatchUp的逻辑(来自logCabin代码)
- Candidate在Cold,new下处理RequestVote RPC的逻辑
- Candidate在Cold,new下确认获得majority投票的逻辑

## JointConsensus Configuration状态转换
![Configuration States](https://github.com/daviszhen/raft/blob/master/raft-jointconsensus-configuration-states.png)

## leader配置修改逻辑：
	//不是leader，不使能configuration修改
	If State.role != Leader :
		返回;
	
	//在stable下，开始改变configuration
	If State.currentConfiguration.state != Stable:
		返回;
	
	//叠加Cnew中的server
	State.currentConfiguration.state = Staging;
	形成Cold,new;
	
	//等待Cnew 中Server CaughtUp
	//TODO:CaughtUp的细节待明确。Peer的CatchUp的逻辑:
	If Cnew中Server没有全部CaughtUp:
		终止configuration修改;
		恢复configuration;
		返回；
	
	Append Cold,new  to State.log;
	joint_index = State.log.lastIndex;
	
	新Cold,new 生效;
	State.currentConfiguration.state = Transitional;
	
	
	//等待join_index被commited;
	在Cold,new下，index已提交的判断条件:
		Index在Cold中的majority被提交;
		并且
		Index在Cnew中的majority被提交;
		
		If index > State.commitIndex:
			State.commitIndex = index;
		
		If 此leader既不在Cold中，又不在Cnew中:
			变到Follower;
			恢复configuration;
			返回;
		
	while State.commitIndex < joint_index:
		Loop;
	
	Cold,new被提交;
	
	Append Cnew to log;
	newCIndex=State.log.lastIndex;
	Cnew生效;
	State.currentConfiguration.state = Stable;
	
	在Cnew下，index已提交的判断条件:
		index在Cnew中的majority被提交;
		
		If index > State.commitIndex:
			State.commitIndex = index;
		
	//等待newCIndex被提交
	While !(newCIndex > joint_index && commitIndex >= newCindex):
		Loop;
	
	//joint_index和newCIndex 已被commited。
	Cnew已经被提交;
	If 此leader不在Cnew中:
		变到Follower;
		返回;

## Follower配置修改逻辑：
	 
	//补充道AE RPC的处理逻辑中
	If RPC request is AppendEntries RPC:
		
		//在将leader的Entry拼接到State.log之后;
		If State.log[some index]中是Configuration:
			使configuration生效;

## Peer的CatchUp的逻辑(来自logCabin代码):
	(Raft book 4.2.1 Catching up new servers?)

Leader:

	If RPC response is AppendEntries RPC:
		…
		//在RPC.results.true, 且matchIndex[i]和nextIndex[i]更新之后
		If ! peer.isCaughtUp && peer.thisCatchUpIterationGoalId <= peer.matchIndex:
			Duration = now - peer.thisCatchUpIterationStart;
			If  (peer.lastCatchUpIterationMs - duration) < ELECTION_TIMEOUT :
				Peer.isCaughtUp = true;
			Else:
				peer.lastCatchUpIterationMs = duration;
				peer.thisCatchUpIterationStart = now();
				peer.thisCatchUpIterationGoalId = State.log.lastIndex;

## Candidate在Cold,new下处理RequestVote RPC的逻辑：
	
	If RPC response is RequestVote RPC:
		
		//Cold,new情况下的计数
		If State.currentConfiguration.state == Transitional:
			
			If RPC.Results.voteGranted == True:
				If RPC.peer in Cold:
					State.currentConfiguration.Cold.投票数++;
				Else if RPC.peer in Cnew:
					State.currentConfiguration.Cnew.投票数++;

## Candidate在Cold,new下确认获得majority投票的逻辑:
	
	If State.currentConfiguration.state == Transitional:
		If State.currentConfiguration.Cold.投票数 并且 State.currentConfiguration.Cnew.投票数:
			State.role=leader;
			去执行leader的逻辑;
		
