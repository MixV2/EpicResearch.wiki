TODO, this is just for reference as of now

`/api/game/v2/matchmakingservice/ticket/player/`id`

matchmaking pools:
```
EFortMatchmakingPool::Any
EFortMatchmakingPool::Desktop
EFortMatchmakingPool::PS4
EFortMatchmakingPool::XboxOne
EFortMatchmakingPool::Mobile
EFortMatchmakingPool::Test
EFortMatchmakingPool::Switch
```

matchmaking cancel reasons:
```
.rdata:00007FF61A5343B8	00000025	C	EMatchmakingCancelReasonV2::Explicit
.rdata:00007FF61A5343F8	00000028	C	EMatchmakingCancelReasonV2::JoinedParty
.rdata:00007FF61A534430	00000026	C	EMatchmakingCancelReasonV2::LeftParty
.rdata:00007FF61A534458	0000002E	C	EMatchmakingCancelReasonV2::PartyMemberJoined
.rdata:00007FF61A534488	0000002C	C	EMatchmakingCancelReasonV2::PartyMemberLeft
.rdata:00007FF61A5344C8	00000027	C	EMatchmakingCancelReasonV2::PlayReplay
.rdata:00007FF61A5344F8	00000028	C	EMatchmakingCancelReasonV2::UIDestroyed
.rdata:00007FF61A534520	00000028	C	EMatchmakingCancelReasonV2::PCDestroyed
.rdata:00007FF61A5345A8	0000002C	C	EMatchmakingCancelReasonV2::AppBackgrounded
.rdata:00007FF61A5345D8	0000002B	C	EMatchmakingCancelReasonV2::HotfixOutdated
.rdata:00007FF61A534608	0000002B	C	EMatchmakingCancelReasonV2::TournamentOver
.rdata:00007FF61A534648	00000024	C	EMatchmakingCancelReasonV2::Unknown
```

matchmaking errors:
```
.rdata:00007FF61A534900	0000001D	C	EMatchmakingErrorV2::Success
.rdata:00007FF61A534920	0000001E	C	EMatchmakingErrorV2::Canceled
.rdata:00007FF61A534940	00000020	C	EMatchmakingErrorV2::NeedUpdate
.rdata:00007FF61A534960	00000025	C	EMatchmakingErrorV2::VersionMismatch
.rdata:00007FF61A534988	00000021	C	EMatchmakingErrorV2::NotLoggedIn
.rdata:00007FF61A5349C0	00000029	C	EMatchmakingErrorV2::NoIdentityInterface
.rdata:00007FF61A5349F0	00000028	C	EMatchmakingErrorV2::NoSessionInterface
.rdata:00007FF61A534A18	00000026	C	EMatchmakingErrorV2::AlreadyInSession
.rdata:00007FF61A534A40	00000028	C	EMatchmakingErrorV2::FindSessionFailure
.rdata:00007FF61A534A68	00000030	C	EMatchmakingErrorV2::FailedToQueryEncryptionKey
.rdata:00007FF61A534A98	0000002E	C	EMatchmakingErrorV2::FailedToRefreshAuthToken
.rdata:00007FF61A534B08	0000002C	C	EMatchmakingErrorV2::FailedToCleanupSession
.rdata:00007FF61A534B38	00000029	C	EMatchmakingErrorV2::FailedToJoinSession
.rdata:00007FF61A534B68	0000002D	C	EMatchmakingErrorV2::FailedToTravelToSession
.rdata:00007FF61A534B98	00000022	C	EMatchmakingErrorV2::Unauthorized
.rdata:00007FF61A534BC0	00000026	C	EMatchmakingErrorV2::BannedFromAthena
.rdata:00007FF61A534BE8	00000030	C	EMatchmakingErrorV2::BannedFromAthenaForExploit
.rdata:00007FF61A534C18	00000034	C	EMatchmakingErrorV2::BannedFromAthenaForTeamKilling
.rdata:00007FF61A534CA0	00000030	C	EMatchmakingErrorV2::BannedFromAthenaForTeaming
.rdata:00007FF61A534CE0	0000002B	C	EMatchmakingErrorV2::InvalidCustomMatchKey
.rdata:00007FF61A534D80	00000031	C	EMatchmakingErrorV2::FailedToContactGameServices
.rdata:00007FF61A534DF8	0000002A	C	EMatchmakingErrorV2::FailedToConnectToMMS
.rdata:00007FF61A534E28	0000002B	C	EMatchmakingErrorV2::MMSCommunicationIssue
.rdata:00007FF61A534E58	0000002A	C	EMatchmakingErrorV2::ServiceReturnedError
.rdata:00007FF61A534E88	0000002F	C	EMatchmakingErrorV2::PlaylistNoLongerAvailable
.rdata:00007FF61A534EB8	0000003C	C	EMatchmakingErrorV2::CrossplayUnsetWithInputDevicePoolShift
.rdata:00007FF61A534EF8	00000037	C	EMatchmakingErrorV2::CrossplayNeededForTournamentMatch
.rdata:00007FF61A534F30	00000029	C	EMatchmakingErrorV2::MatchmakingDisabled
.rdata:00007FF61A534F60	00000022	C	EMatchmakingErrorV2::UnknownError
```