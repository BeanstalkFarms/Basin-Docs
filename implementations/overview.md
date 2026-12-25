# Overview

See the [contract directory](../resources/contracts.md) for deployed addresses and the [audit reports](../resources/audits.md) for the versions each review covered.

### Constant Product 2 Well Function

See [ConstantProduct2.sol](https://github.com/BeanstalkFarms/Basin/blob/master/src/functions/ConstantProduct2.sol).

### Stable2 Well Function

The BEAN:USDC and BEAN:USDT Wells on Arbitrum use Stable2 v1.2.0. See [Stable2.sol](https://github.com/BeanstalkFarms/Basin/blob/master/src/functions/Stable2.sol).

### Multi Flow Pump

On Arbitrum, BEAN:USDC, BEAN:USDT and BEAN:WBTC use the Pump introduced in [EBIP-26](https://github.com/BeanstalkFarms/Beanstalk/issues/1210). If it cannot calculate a valid capped update, it keeps the last valid capped reserves. See [Multi Flow Pump](multi-flow-pump.md).

### Well Implementation

See [Well.sol](https://github.com/BeanstalkFarms/Basin/blob/master/src/Well.sol).

### Upgradable Well Implementation

See [WellUpgradeable.sol](https://github.com/BeanstalkFarms/Basin/blob/master/src/WellUpgradeable.sol).

### Aquifer Implementation

See [Aquifer.sol](https://github.com/BeanstalkFarms/Basin/blob/master/src/Aquifer.sol).
