# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Show the route tables on both sides. Why does peering need a route in each VPC? What would you see if you added only one?

**Your answer:**

Each VPC needs its own route to the other one, because if only one side has it, my request gets there but the answer can't find its way back, so the connection just times out.

### Q2. Peering is not transitive. If VPC A peers with B and B peers with C, can A reach C? What would you use instead for ten VPCs?

**Your answer:**

No, A can't reach C through B, because peering only works between the two VPCs that are directly connected, so for ten VPCs I'd use a Transit Gateway where each VPC connects once to a central hub instead of making 45 separate peering connections.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```
PASS  no AWS keys in the repository
Your handle: mark (the checks look only at resources tagged student=mark)
PASS  the two networks exist (staging 10.1.0.0/16 and analytics 10.2.0.0/16)
== The peering ==
PASS  an ACTIVE peering connection joins staging and analytics (requested and accepted)
PASS  the peering connection is tagged student=mark (the teardown proof looks for that tag)
== Routes (both directions) ==
PASS  staging has a route to 10.2.0.0/16 through the peering (the reply must find its way back)
PASS  analytics has a route to 10.1.0.0/16 through the peering
== The firewall on the staging server ==
PASS  the staging server accepts exactly one thing: TCP 80 from 10.2.0.0/16
== What the servers say ==
PASS  the analytics server reports peer-http = ok (it just reached the staging server over the peering)

ALL CHECKS PASSED (8/8)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```
Checking account 686699774218, region us-east-1, handle mark
PASS  no running or stopped server tagged student=mark
PASS  no VPC tagged student=mark
PASS  no internet gateway or subnet tagged student=mark
PASS  no active or pending peering connection tagged student=mark
PASS  no role or instance profile clippy-peering-role-mark

TEARDOWN VERIFIED (5/5) in account 686699774218
```
