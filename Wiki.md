Welcome to the HypoTest wiki!
# Contents
[Variables](https://github.com/sosb0ii/HypoTest/wiki/_new#variables-used)\
[Labels](https://github.com/sosb0ii/HypoTest/wiki/_new#labels-used)

***

# Variables used
Fill out later


# Labels used
Labels are two-character tags that can be skipped to by a menu or a `Goto` command. Here they are sorted by line.\
006 `H0` - Null Hypothesis. Contains a menu to determine 1 or 2 tests for µ or p; directs to `1M`, `2M`, `1P`, or`2P`.\
012 `1M` - 1-sample tests for µ. "M" because µ; directs to `ZM` or `TM`\
016 `ZM` - σ is known; Q=1 (#1 on the list of hypothesis tests); `Goto IM`\
019 `TM` - σ is unknown; Q=2; `Goto IM`\
024 `2M` - 2-sample tests for µ; directs to `2Z` or `2T`\
028 `2Z` - σ is known; Q=3; `Goto IM`\
031 `2T` - σ is unknown; Q=4; `Goto IM`\
036 `1P` - 1-sample test for p; Q=5; `Goto DP`\
043 `2P` - 2-sample test for p; If H=0, Q=7; otherwise Q=6; `Goto DP`
053 `IM` - Information for tests of µ; directs to `MS` or `MD` for statistics or data\
057 `MS` - Input statistics, dependent on Q-value; `Goto` `01`, `02`, `03`, or `04` based on Q\
099 `MD` - Input data lists, dependent on Q-value; `Goto` `01`, `02`, `03`, or `04` based on Q\
158 `DP` - Information for tests of p; directs to `PP` or `PS` for given p̂ or success count\
161 `PP` - Input p̂ and sample size for sample(s); `Goto` `05`, `06`, or `07` based on Q\
184 `PS` - Input success count and sample size for sample(s); `Goto` `05`, `06`, or `07` based on Q\
218 `01` - Explain test statistic calculation; `Goto S8`\
226 `02` - Explain test statistic calculation; `Goto S8`\
237 `03` - Explain test statistic calculation; `Goto S8`\
218 `04` - Explain test statistic calculation; `Goto S8`\
245 `05` - Explain test statistic calculation; `Goto S8`\
257 `06` - Explain test statistic calculation; `Goto S8`\
265 `07` - Explain test statistic calculation; `Goto S8`\
286 `S8` - Step 8 in Hypothesis testing; 'PV' for P-Value confuses TI; Check and multiply for tails; `Goto IP`\
294 `IP` - Interpretation; a caution; direct to `AS`, `TS`, `H0`, or `QT`\
297 `AS` - List of assumptions by Q; `Goto IP`\
332 `TS` - Test statistic formulae; under development; should show by Q; `Goto IP`\
338 `QT` - Quits, but not before a visual demo of the word "STATS"; `STOP`