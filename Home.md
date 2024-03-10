# Welcome to the solnumeriprimi wiki!

**UNDERSTANDING HASH RATE AND POWER CONSUMPTION IN ASIC CHIPS**
[reference: LMS](https://linearmicrosystems.com/understanding-hash-rate-and-power-consumption-in-asic-chip/)

ASIC chips, or application-specific integrated circuit chips, are specialized hardware designed to perform a single task, typically cryptocurrency mining. These chips have been increasingly popular in recent years due to their ability to mine cryptocurrencies much more efficiently than traditional CPUs and GPUs. Two important factors to consider when it comes to ASIC chips are their hash rate and power consumption. In this article, we will delve into these factors and their significance in ASIC chips.

WHAT IS HASH RATE?
[Hash rate](https://www.businessinsider.com/personal-finance/hash-rate) is a measure of the processing power of an ASIC chip, and it is typically measured in hashes per second (H/s). It is the speed at which the chip can solve complex mathematical problems and verify transactions on a cryptocurrency network. The higher the hash rate, the more calculations the chip can perform in a given time, which leads to faster mining and more rewards.

Hash rate is a crucial factor to consider when selecting an ASIC chip for cryptocurrency mining. Different cryptocurrencies have varying levels of difficulty, and the hash rate of the chip needs to be high enough to solve the problems efficiently. Otherwise, it could lead to lower mining rewards or even a loss.

WHAT IS POWER CONSUMPTION?
Power consumption is the amount of energy an ASIC chip uses to perform its tasks. It is measured in watts (W) and is an essential factor to consider when selecting a chip. ASIC chips that consume too much power can be expensive to operate, and the energy costs can eat into the profits of mining.

Power consumption is closely related to the chip’s efficiency. More efficient ASIC chips use less power to perform their tasks, which translates to lower operating costs and more profits. Therefore, it is essential to balance the chip’s hash rate and power consumption to ensure maximum profitability.

HOW DO HASH RATE AND POWER CONSUMPTION AFFECT MINING PROFITS?
The hash rate and power consumption of ASIC chips have a significant impact on the profitability of cryptocurrency mining. Higher hash rates lead to faster mining and more rewards, but they also consume more energy. On the other hand, lower hash rates consume less power, but they take longer to mine and have lower rewards.

To maximize profitability, miners need to balance the hash rate and power consumption of their ASIC chips. They need to calculate the cost of energy, the mining rewards, and the expected lifespan of the chip to determine the most profitable option. ASIC chips that consume too much power can eat into the profits, while chips with lower hash rates can lead to missed opportunities.

FACTORS THAT AFFECT HASH RATE AND POWER CONSUMPTION
Several factors can affect the hash rate and power consumption of ASIC chips. The most important of these factors is the chip’s manufacturing process, the number of transistors, and the chip’s cooling system.

The manufacturing process determines the chip’s efficiency, and newer chips manufactured with the latest technology tend to be more efficient. The number of transistors on the chip determines its processing power and, in turn, its hash rate. Finally, the cooling system of the chip affects its power consumption, as chips that operate at high temperatures consume more power.

CONC

**Breaking Down Watts -> kWh -> J/TH -> Hashrate**
[reference: luxor](https://medium.com/luxor/energy-consumption-kwh-to-hashrate-ph-s-guide-for-bitcoin-mining-b0c02872c089)

Wattage (W)
A watt is a unit of power.

Power is a measure of the rate at which energy flows. Watts are a similar measurement to kilometers-per-hour as they indicate how fast electrons are travelling. One watt is equivalent to electricity flowing at a rate of one joule per second in the metric system.

Sometimes total watts are also referenced as Consumption or Reference Power on Wall on platforms that are selling ASICs.

KiloWatt-Hour (kWh)
kWh is a measure of energy (Involves Power &Time).

Energy is defined as the capacity to do work, such as hashing (mining). If you run a 3,000-watt Antminer T17+ for one hour, you’ve used 3,000 watt-hours, or 3.0 kWh. In other words, 3.0 kWh is the amount of energy you need to run a T17+ for an hour.


Usually the ASICs specs come with a +/- 10% and seem to get overclocked their reported energy consumption pretty easily. So if a T17+ says it consumes 3.0 it will likely go considerably higher. For simplicity lets assume no overclocking.


Specs from the Bitmain Antminer S17+ Released Dec 2019
Almost every time you hear a miner talking about their cost they are referencing the electricity cost for a kWh. So if they say “I have 4 cent power” what they mean is they pay the electricity company (or hosting facility) 4 cents USD per kWh.

On a per month basis that would be:

($0.04 USD per kWh) x (24 hours/day) x (30.42 day/month )

= ~$30 of cost per month per kWh

So to get the price of hosting a T17+ for a month just multiply its kWh (3.0) by that total ($30) to get $90 USD/Month

MegaWatt (MW)
The term megawatt is usually used by a farm or colocation operator to describe how large their mining operations are.

A 1 MegaWatt farm, running at 100% capacity generates 1,000,000 watts of power per hour (or 1,000 kW/h). So the plant produces 365 x 24 x 1 MegaWatt hours of total power a year.

However a 100% load factor is not feasible for an operation as the breakers and wires can’t usually take a continuous load. Around 80% capacity factor is more realistic.

So a 1MW farm can power up to 800kWh. If each S17+ is 3kWh then the farm can host 267 machines.


2.5MW Transformer Being Placed Outside a Farm
Hashing Power
A hash is the output of a hash function. Hash rate is the speed at which a computer is completing an operation in the cryptocurrency’s code. Hashrate is measured in hashes per second. A higher hashrate increases a miner’s opportunity of finding the next block and receiving the block reward.

If you join a [PPS pool](https://medium.com/luxor/mining-pool-payment-methods-pps-vs-pplns-ac699f44149f), your payout (i.e. Revenue) is dependant on your hashrate.

A terahash (TH) is equal to one trillion (1,000,000,000,000) hashes per second.

Miner Efficiency
Now is when things get a bit thicker so put on your math hat.

The efficiency of an ASIC is one of the most important specs when considering a purchase. It is essentially how many shares (revenue) can the machine produce per unit of energy (cost). So this should give you a rough sense of profitability differences when comparing ASICs

The T17+ has a reference power efficiency on wall of 44.0 J/TH (at @25°C). And if you remember our watt calculation from above 1 Watt = 1 Joule per second.

So to get to kWh per TH, the calculation for a T17+ is:

[44 Joules / (60 seconds x 60 minutes)] / (1000 Watts/kW)

= 0.000012222 kWh / TH.

So at an electricity price of $0.04 kWH (referenced above) a miner would be paying $0.0000004889 a TH.

And as a proof, if you multiply that cost by the stated TH/s of the ASIC (73) and by seconds in a month (60 x 60 x 24 x 30.42) and by the kWh of the machine (3.0) you should get back to the monthly hosting cost.

$0.0000004889 a TH x (73TH/s) x (60 x 60 x 24 x 30.42) / (3.0kWh) = $30

Conclusion
So a 1MW farm can power 267 machines, each machine produce 73TH/s which will contribute a total of ~20PH.

Already a miner or interested in getting started?

Follow us on Twitter! We’re happy to help: https://twitter.com/LuxorTechTeam

We’re also on Discord. Ping us there at https://discord.gg/5qPRbDS

Hash Rate Calculations:
1 kilo hash per second is one thousand (1,000) hashes per second
1 mega hash per second is one million (1,000,000) hashes per second.
1 giga hash per second is one billion (1,000,000,000) hashes per second.
1 tera hash per second is one trillion (1,000,000,000,000) hashes per second.
1 peta hash per second is one quadrillion (1,000,000,000,000,000) hashes per second.
1 exa hash per second is one quintillion (1,000,000,000,000,000,000) hashes per second.
Power Calculations:
1 kilowatt is one thousand (1,000) watts
1 megawatt is one million (1,000,000) watts
1 gigawatt is one billion (1,000,000,000) watts


---
According to Mike Murray, creator of The Geek Pub, a $2500 ASIC miner is as powerful as 400 GPUs, or 12,000 CPUs, which would cost $18 million. For reference, as of February 2018, the Bitmain Antminer S9 possessed the highest available hashrate at ~14 TH/s, with an efficiency of ~0.1 Joule per GH/s, and cost $3200 on Amazon, not including the power supply.

Downsides of the mining business

A first downside of the surge of huge mining business is that the increased hashing power in the network considerably raises the difficulty rate. This, together with the sky-high prices of ASIC miners, has made mining on personal computers impossible for common users, which conflicts with the original spirit that absolutely anyone can mine Bitcoin for themselves, without having to pay fees to a third party.

Mining power may become distributed throughout several large companies that will either lend this power or mine bitcoins for themselves. If the second scenario plays out, user-based mining will disappear altogether.

Another big problem is that any one company may lay hold of 51% of the network’s computing power, successfully monopolizing control of the protocol.

