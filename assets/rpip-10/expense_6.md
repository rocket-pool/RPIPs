This expense funds the core protocol development team from **2026-10-22** until **2027-10-21** (intervals 55 through 67).

It is the first annual payment under [RPIP-88](../../RPIPs/RPIP-88.md), which superseded [RPIP-37](../../RPIPs/RPIP-37.md) and passed its [pDAO vote](https://rocketdash.net/vote/0x1fad33d73483a42e31dc2e8d7ef9c7f53186a8eddf6cfdd2bdc4dbc5a42f1295) on 2026-11-26.

The core protocol development team will provide quarterly updates on the roadmap progress before the following dates:
- 2027-01-26
- 2027-04-26
- 2027-07-26
- 2027-10-21

The amount will be paid in a lump-sum payment of: `130509.132132870417196209` RPL, which is `80%` of the pDAO Reserve Treasury allocation over that time.

### Calculation
Calculates the amount of RPL to be spent on core protocol development. It projects RPL inflation for 1 year, takes the pDAO Reserve Treasury allocation of that inflation, and multiplies it by the percentage allocated to core protocol development.

```math
$$
ProtocolFunding = StartSupply * (InflationPerDay^{364}-1) * pDAOPercentage * ReservePercentage * DevelopmentPercentage
$$
```

Where:
- $ProtocolFunding$ is the lump-sum payment of RPL to be paid for protocol development funding.
- $StartSupply$ is the RPL supply at the given start block. The core protocol team have been paid up to reward interval 54 (2026-10-22). So the start supply is the supply after the interval 54 inflation mint, at block `26246514`: `22960788.013613205579132081 RPL`.
- $InflationPerDay$ is the standard RPL inflation day rate, queried from the RPL token contract (`getInflationIntervalRate`): `1000133680617113500`.
  https://etherscan.io/token/0xd33526068d116ce69f19a9ee46f0bd304f21a51f#readContract
- $pDAOPercentage$ is the pDAO share of RPL inflation, `47.5%`, set by [RPIP-81](../../RPIPs/RPIP-81.md) and queried from `RocketDAOProtocolSettingsRewards` (`getRewardsClaimerPerc("rocketClaimDAO")`).
- $ReservePercentage$ is the Reserve Treasury share of the pDAO allocation, `30%`, per [RPIP-10](../../RPIPs/RPIP-10.md).
- $DevelopmentPercentage$ is set at `80%` of the Reserve Treasury allocation by [RPIP-88](../../RPIPs/RPIP-88.md).
- The funding period is 13 reward intervals (364 days), so it begins and ends with reward periods. It begins where the last period ended, so no adjustment for overlapping days is needed.
- If the RPL inflation day rate or the pDAO percentage changes in this period (for example, through the post-Saturn 2 changes in [RPIP-81](../../RPIPs/RPIP-81.md)), the corrected payment difference is to be added to the team's next yearly budget.

Calculated as:

```python
>>> start = 22960788013613205579132081
supply = start
for _ in range(364):
  supply *= 1000133680617113500
  supply //= 10**18
inflation = supply - start
inflation * 475 * 30 * 80 // (1000 * 100 * 100) / 10**18
130509.13213287042
```

Which gives:

| | RPL |
|---|---|
| Projected inflation (364 days) | 1,144,816.95 |
| pDAO allocation (47.5%) | 543,788.05 |
| Reserve Treasury allocation (30%) | 163,136.42 |
| **Protocol development funding (80%)** | **130,509.13** |
