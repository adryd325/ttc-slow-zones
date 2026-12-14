# ttc-slow-zones
This repository tracks changes of the [TTC's reduced speed zones](https://www.ttc.ca/riding-the-ttc/Updates/Reduced-Speed-Zones) over time with git.

The TTC's internal slow-zone list changes multiple times a day and publsihed data lags behind, so this repo isn't *perfect*.

Updated: 2026-12-14 11:02

![Map of the TTC's slow zones](./map-current.png)  
<small>The map graphic pulled from the TTC's website doesn't always match the slow-zones listed in the table below.</small>


```diff
  | Ln | From           | To             | Direction            |
  | -- | -------------- | -------------- | -------------------- |
  | 1  | Sheppard West  | Wilson         | South towards Finch  |
  | 1  | Yorkdale       | Wilson         | North towards VMC    |
- | 1  | Cedarvale      | Glencairn      | North towards VMC    |
+ | 1  | Yorkdale       | Lawrence West  | South towards Finch  |
  | 1  | Cedarvale      | St. Clair West | South towards Finch  |
  | 1  | St. Clair West | Cedarvale      | North towards VMC    |
  | 1  | St. Clair West | Dupont         | South towards Finch  |
+ | 1  | St. George     | Museum         | South towards Finch  |
  | 1  | Osgoode        | St. Andrew     | South towards Finch  |
  | 1  | St. Andrew     | Osgoode        | North towards VMC    |
  | 1  | St. Andrew     | Union          | South towards Finch  |
  | 1  | Union          | King           | North towards Finch  |
  | 1  | Queen          | TMU            | North towards Finch  |
+ | 1  | Wellesley      | Bloor-Yonge    | North towards Finch  |
  | 1  | Davisville     | Eglinton       | North towards Finch  |
  | 1  | York Mills     | Sheppard-Yonge | North towards Finch  |
  | 2  | Christie       | Bathurst       | East towards Kennedy |
```

<small>Diff between the previous table on the TTC's website and the current one</small>
