
The purpose of this page is to record a list of hardfork block numbers.

`cat replay.log | grep HARDFORK | cut -d ']' -f 2 | cut -d ' ' -f 3,6`

As of [PR 2616](https://github.com/steemit/steem/pull/2616) these ops will be indexed by history plugin as impacting `initminer`, so will probably automatically be displayed in the history of `initminer` on UI's that rely on `steemd`'s built-in history indexing.

- 1 905693
- 2 934585
- 3 953363
- 4 1041497
- 5 1934236
- 6 2790882
- 7 2889019
- 8 2889959
- 9 3202773
- 10 3239649
- 11 3276913
- 12 3533567
- 13 4105155
- 14 5137542
- 15 6547932
- 16 7353249
- 17 10629455
- 18 10629486
- 19 12988978
