data BreakInfoSource
Constructors
BreakInfo
 
breakInfo_module :: Module
breakInfo_number :: !Int
breakInfo_vars :: [(Id, Word16)]
breakInfo_resty :: Type


Instances
Outputable BreakInfo
 
```haskell
data ResumeSource
  Resume 
    resumeStmt :: String
    resumeThreadId :: ThreadId
    resumeBreakMVar :: MVar ()
    resumeStatMVar :: MVar Status
    resumeBindings :: ([TyThing], GlobalRdrEnv)
    resumeFinalIds :: [Id]
    resumeApStack :: HValue
    resumeBreakInfo :: Maybe BreakInfo
    resumeSpan :: SrcSpan
    resumeHistory :: [History]
    resumeHistoryIx :: Int
```
