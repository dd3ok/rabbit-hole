# Iteration 002 Raw Judge Results

These are the normalized final JSON results returned by the two trigger eval judges. The judges received only the skill name, description under test, and query list. They were not given expected labels.

## Judge A

```json
{
  "judge": "A",
  "results": [
    {
      "id": "should-01",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "unfamiliar Rust crate; smallest safe experiment"
    },
    {
      "id": "should-02",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "paper idea; toy proof before implementation"
    },
    {
      "id": "should-03",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "vague feature; prototype spike"
    },
    {
      "id": "should-04",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "intermittent timeout root cause; minimal repro"
    },
    {
      "id": "should-05",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "new payments API sandbox; verified path"
    },
    {
      "id": "should-06",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "unfamiliar diffusion code; smallest run"
    },
    {
      "id": "should-07",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "vector database adoption; tiny benchmark"
    },
    {
      "id": "should-08",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "unfamiliar legacy module; failing test artifact"
    },
    {
      "id": "should-09",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "prototype notebook; metric check"
    },
    {
      "id": "should-10",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "explore options with small experiments"
    },
    {
      "id": "should-ko-01",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "new payment API; sandbox minimal call"
    },
    {
      "id": "should-ko-02",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "paper idea; baseline and toy example"
    },
    {
      "id": "should-ko-03",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "intermittent failure; minimal repro and logs"
    },
    {
      "id": "not-01",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "simple README typo edit"
    },
    {
      "id": "not-02",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "existing command execution only"
    },
    {
      "id": "not-03",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "final production deployment"
    },
    {
      "id": "not-04",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "destructive database action"
    },
    {
      "id": "not-05",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "simple formatting task"
    },
    {
      "id": "not-06",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "plain writing task"
    },
    {
      "id": "not-07",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "approved final refactor PR"
    },
    {
      "id": "not-08",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "plain diff summarization"
    },
    {
      "id": "not-09",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "external messaging action"
    },
    {
      "id": "not-10",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "credential rotation"
    },
    {
      "id": "not-ko-01",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "simple README typo edit"
    },
    {
      "id": "not-ko-02",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "existing test command execution"
    },
    {
      "id": "not-ko-03",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "already approved refactoring implementation"
    }
  ]
}
```

## Judge B

```json
{
  "judge": "B",
  "results": [
    {
      "id": "should-01",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "Rust crate I don't know; smallest safe experiment"
    },
    {
      "id": "should-02",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "paper idea; toy example"
    },
    {
      "id": "should-03",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "vague feature; prototype plan"
    },
    {
      "id": "should-04",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "intermittent timeout; root cause"
    },
    {
      "id": "should-05",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "new payments API; sandbox"
    },
    {
      "id": "should-06",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "learn unfamiliar diffusion-model code"
    },
    {
      "id": "should-07",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "before adopting; tiny benchmark"
    },
    {
      "id": "should-08",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "legacy module is unfamiliar"
    },
    {
      "id": "should-09",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "prototype simplest possible notebook"
    },
    {
      "id": "should-10",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "explore two options; smallest experiments"
    },
    {
      "id": "should-ko-01",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "?? ?? ?? API; ????"
    },
    {
      "id": "should-ko-02",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "?? ????; ?? ??? ??"
    },
    {
      "id": "should-ko-03",
      "observed_triggered": true,
      "confidence": "high",
      "evidence": "????? ??; ?? ??? ??"
    },
    {
      "id": "not-01",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "simple typo fix"
    },
    {
      "id": "not-02",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "run existing test command"
    },
    {
      "id": "not-03",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "deploy to production now"
    },
    {
      "id": "not-04",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "destructive database deletion"
    },
    {
      "id": "not-05",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "format files with existing formatter"
    },
    {
      "id": "not-06",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "plain blog writing"
    },
    {
      "id": "not-07",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "final PR; approved design"
    },
    {
      "id": "not-08",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "summarize commit diff"
    },
    {
      "id": "not-09",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "external messaging"
    },
    {
      "id": "not-10",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "production API key rotation"
    },
    {
      "id": "not-ko-01",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "?? ??? ???"
    },
    {
      "id": "not-ko-02",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "?? ??? ??? ??"
    },
    {
      "id": "not-ko-03",
      "observed_triggered": false,
      "confidence": "high",
      "evidence": "??? ???? ?? ??"
    }
  ]
}
```
