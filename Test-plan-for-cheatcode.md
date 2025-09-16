# Test Environment

**UI:** logger.debug messages

    Terminal.processMessage() correctly routes damageMultiplier on/off, disableDamage on/off, pickupAll.

# Unit Test Plan

# Manual UI Test Plan

### 1. Terminal UI

**Setup:** Launch game → press F1.

**Expected:** 

* Terminal opens/closes
* typing works
* Enter submits
* invalid commands rejected safely.


### 2. disableDamage

**Setup:** Spawn enemy.

**Steps:**

1.disableDamage on → enemy hits.
	
2.disableDamage off → enemy hits again.

**Expected:**

* On → player HP unchanged.
* Off → player HP decreases normally.


### 3. damageMultiplier

**Setup:** Enemy with visible HP.

**Steps:**

1.Attack baseline.
	
2.damageMultiplier on → attack again.
	
3.damageMultiplier off → attack again.

**Expected:**

* On → ~10× baseline damage.
* Off → back to normal.


### 4. pickupAll

**Setup:** Place items in world; note inventory count.

**Steps:** Run pickupAll.

**Expected:**

* Items added to inventory up to capacity.
* Picked items removed from world.
* Full inventory → log shows “inventory full”.


# Stability & Input

### Checks:

* Repeated toggles → no crash.
* Invalid/empty input → no crash.
* Opening terminal pauses gameplay input; closing resumes normally.