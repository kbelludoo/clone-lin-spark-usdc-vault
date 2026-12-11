# clone-lin-spark-usdc-vault

Experimental **LIN** clone of Spark `UsdcVault`
`convertToShares` / `previewDeposit` / `previewMint` (uint64-scale).
USDC 6-dec → sUSDS chi; convert ignores PSM fees; previewDeposit subtracts tin.

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sparkdotfi/spark-vaults](https://github.com/sparkdotfi/spark-vaults) `78d37c8919f0d8c9943db02b9bca7077b6c38c10`
  - `src/UsdcVault.sol` sha256 `cf100c0d5faefec0576673f53189363ec2e78d02d3730d9d65c7ec1a3794ba57` blob `0a5b3c0bea4cea92da1ef827650fa09d40edf6a6`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_spark_usdc_vault.lin`](src/lin_spark_usdc_vault.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/spark_usdc_vault_c11.c`](test/oracles/spark_usdc_vault_c11.c)
- **Transpilable kernel:** [`test/oracles/spark_usdc_vault_kernel.c`](test/oracles/spark_usdc_vault_kernel.c)
- **Proofs (lin-open only):** `examples/spark_usdc_vault/` and `make spark-usdc-vault-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production vault.

Named goldens (uint64-scale, `USDC=1e6`, `WAD'/RAY'=1e9`, `SCALE=1e3`):

| id | inputs | result |
|---|---|---|
| 1 USDC convertToShares | chi=1.0 (fee-ignored) | **1000000000** |
| 1 USDC convertToShares | chi=1.05 | **952380952** |
| 1e9 shares convertToAssets | chi=1.05 | **1050000** |
| 1 USDC previewDeposit | tin=0.1% | **999000000** |
| 1e9 shares previewMint | tin=0.1% ceil / floor | **1001002** / **1001001** |
| tin=WAD / tout=HALTED | | **ok=0** |

Amounts / tin / tout / chi are arguments
(UUPS, ecrecover, IERC1271, GemLike.transferFrom, 1e18 WAD, 10**12 not executed).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from Spark PSM3 quotes and Sky sUSDS convert.

## Reproduce proofs (in lin-open)

```
make spark-usdc-vault-proof
```

## Not claimed

UUPSUpgradeable / ecrecover / IERC1271 permit / 1e18 WAD / 10**12 / uint192 chi / `type(uint256).max`.
LIN replacing Spark, Sky, or the EVM. TVL or dollar savings. zk soundness.
Hidden vault SLOADs.
