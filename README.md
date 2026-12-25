# Tor Traffic Analysis: Research Challenges

MSc Cybersecurity dissertation by Soriful Islam Shoaib, Northumbria University: what makes it so hard to run traffic analysis experiments on the Tor network?

## How the project changed

**The original idea.** I wanted to find out whether a specific network packet could be tracked as it moves through the Tor network.

**What happened.** I started the research and tried to build a lab for the experiments, but ran into several challenges and could not carry them out. Testing on the real Tor network was not an option either. University rules did not allow it, and it could have led to legal problems.

**The new focus.** I changed the aim of the dissertation. Instead of reporting an experiment, it sets out the challenges I faced and the ones other researchers could face when they try to experiment on Tor.

## What I did

- Reviewed more than 10 peer-reviewed sources on traffic analysis, including website fingerprinting and flow correlation.
- Attempted to build a simulated lab with Shadow.
- Recorded the challenges that stopped the experiments.
- Looked at the wider challenges for other researchers: technical, research and legal.

## Types of challenge

| Type | The question it raises |
| --- | --- |
| Technical | Can a realistic Tor lab be built and run with the resources available? |
| Research | Can the method be repeated, and would the results hold outside a lab? |
| Legal and ethical | Is the experiment allowed, and could it affect real Tor users? |

## Key terms

| Term | Meaning |
| --- | --- |
| Tor | A network that hides who is talking to whom by passing traffic through several relays |
| Traffic analysis | Learning from the size, timing and direction of packets, without reading their contents |
| Website fingerprinting | Guessing which site someone visits from the pattern of their traffic |
| Flow correlation | Matching traffic entering Tor with traffic leaving it |
| Shadow | A simulator that runs network software, including Tor, in a controlled environment |

## Key takeaways

- An experiment that cannot be run safely or legally should not be run, even if the question is interesting.
- Changing the aim was better than claiming results I did not have.
- Knowing the obstacles early can help other researchers plan a more realistic study.

## Related work

I also co-authored an IEEE conference paper on the dark web: [The Enigma of the Dark Web: A Duality of Unrestricted Liberty and Unlawfulness](https://doi.org/10.1109/CCICT62777.2024.00053) (CCICT 2024).

> No packets were tracked and no experiments were run on the real Tor network. This repository contains no tools for identifying Tor users.
