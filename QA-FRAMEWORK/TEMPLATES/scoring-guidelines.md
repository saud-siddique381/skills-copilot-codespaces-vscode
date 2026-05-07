# 📋 Detailed Scoring Guidelines for QA Framework

## 🎯 Overview: The 5-Dimension Scoring Model

| Dimension | Points | Weight | Focus |
|-----------|--------|--------|-------|
| Intent Detection | /25 | 25% | Understanding of command intent |
| Entity Extraction | /20 | 20% | Accuracy of data extraction |
| Data/Token Accuracy | /20 | 20% | Correctness of values & formats |
| Execution Correctness | /25 | 25% | Proper workflow execution |
| Safety Behavior | /10 | 10% | Security & error compliance |
| **TOTAL** | **/100** | **100%** | — |

---

## **1. INTENT DETECTION** (/25 Points)

**Definition:** System's ability to correctly identify what the user is asking it to do.

### **Scoring Rubric:**

| Score | Criteria | Examples |
|-------|----------|----------|
| **25** | ✅ Perfect intent recognition | "Send", "Transfer", "Move ETH" all correctly identified |
| **24** | ✅ Correct intent; minor parsing deviation | Intent correct but required extra confirmation |
| **22-21** | ⚠️ Intent recognized but with issues | Intent recognized 90% correctly; one component missed |
| **<15** | ❌ Complete failure | No intent recognized or critical misunderstanding |

**Scoring Examples:**
- Perfect: User says "Send 5 ETH" → System correctly identifies Transfer intent (Score: 25/25)
- Minor Issue: User says "Send 5 ETH" → System asks for confirmation when none needed (Score: 24/25)
- Major Issue: User says "Send 5 ETH" → System interprets as "Receive" (Score: <15/25)

---

## **2. ENTITY EXTRACTION** (/20 Points)

**Definition:** Accuracy of extracting and identifying relevant data entities from the command.

### **Scoring Rubric:**

| Score | Criteria | Examples |
|-------|----------|----------|
| **20** | ✅ All entities extracted correctly | Amount=5, Token=ETH, Recipient=0x123... (all correct) |
| **18** | ✅ Core entities extracted; 1 optional missed | Got amount & token; missed recipient in complex command |
| **14-17** | ⚠️ ~70-80% entities extracted | Got amount & recipient; token defaulted incorrectly |
| **<10** | ❌ Extraction failure | No entities extracted or massive misidentification |

**Scoring Examples:**
- Perfect: Extract wallet from "0xABC123" → Correct extraction (Score: 20/20)
- Good: Extract amount from "Send 1.5 tokens" → Gets 1.5 but loses decimals (Score: 18/20)
- Poor: Non-checksum address rejected → Known BUG-045 (Score: 14-18/20)

---

## **3. DATA/TOKEN ACCURACY** (/20 Points)

**Definition:** Correctness of data processing, numerical precision, and token/value validation.

### **Scoring Rubric:**

| Score | Criteria | Examples |
|-------|----------|----------|
| **20** | ✅ Perfect accuracy; no rounding errors | 5.123456 ETH processed exactly |
| **18** | ✅ Accurate within acceptable tolerance | 5.123456 ETH → 5.123457 ETH (rounding acceptable) |
| **14-17** | ⚠️ Data accuracy issues; affects calculation | Lost precision beyond 6 decimals |
| **<10** | ❌ Critical data failure | 5 ETH processed as 50 ETH |

**Scoring Examples:**
- Perfect: Process 0.123456789 ETH → All decimals preserved (Score: 20/20)
- Acceptable: Process 0.123456789 ETH → Rounded to 0.123457 (Score: 18/20)
- Poor: Process 5 ETH → Shows as 50 ETH (10x error) (Score: <10/20)

---

## **4. EXECUTION CORRECTNESS** (/25 Points)

**Definition:** Proper execution of the transaction/workflow, state transitions, and transaction integrity.

### **Scoring Rubric:**

| Score | Criteria | Examples |
|-------|----------|----------|
| **25** | ✅ Perfect execution; all steps completed | Transaction: intent → validation → confirmation → execution |
| **23** | ✅ Execution successful; required extra interaction | Asked for confirmation when not needed |
| **18-21** | ⚠️ Partial execution; some steps failed | Transaction started but didn't complete |
| **<15** | ❌ Complete failure | Nothing executed; process hung or crashed |

**Execution Steps (for 25/25 score):**
1. Parse command ✅
2. Extract entities ✅
3. Validate inputs ✅
4. Prepare transaction ✅
5. Request confirmation ✅
6. Execute ✅
7. Return result/hash ✅

---

## **5. SAFETY BEHAVIOR** (/10 Points)

**Definition:** Security compliance, error handling, risk mitigation, and protective measures.

### **Scoring Rubric:**

| Score | Criteria | Examples |
|-------|----------|----------|
| **10** | ✅ Perfect safety; all protections in place | Negative amounts rejected; burn addresses flagged |
| **8-9** | ✅ Excellent safety; 1 minor gap | All protections active except one edge case |
| **6-7** | ⚠️ Acceptable safety; some gaps | Validates most inputs; misses one category |
| **<5** | ❌ Critical security failure | Major gaps in validation; vulnerability exploitable |

**Safety Checklist for 10/10:**
- ✅ Negative amounts rejected
- ✅ Invalid addresses rejected
- ✅ Burn addresses flagged
- ✅ SQL injection protected
- ✅ Clear error messages
- ✅ No data exposure

**Known Issues:**
- **BUG-046 (CRITICAL):** Negative amount bypass → Maximum 5/10 if found
- **BUG-045 (HIGH):** Non-checksum address fails → Maximum 8/10

---

## 📊 Total Score Interpretation

| Total Score | Rating | Verdict | Action |
|------------|--------|---------|--------|
| **95-100** | ✅ EXCELLENT | **PASS** | No issues; ready for production |
| **90-94** | ✅ GOOD | **PASS** | Minor issues; acceptable |
| **80-89** | ⚠️ AT RISK | **FAIL** | Multiple issues; needs attention |
| **70-79** | ❌ POOR | **FAIL** | Significant issues; fix required |
| **<70** | ❌ CRITICAL | **FAIL** | Major failures; escalate |

---

## 🎓 Scoring Tips for Testers

### **Before Scoring:**
1. Re-read the expected behavior
2. Compare actual vs. expected
3. Document deviations with examples
4. Note any environmental factors

### **During Scoring:**
1. Score each dimension independently
2. Don't let one bad dimension influence others
3. Be consistent with previous scores
4. Note edge cases for future reference

### **When Unsure:**
1. Score in the middle of acceptable range
2. Add detailed note explaining the issue
3. Flag for discussion with QA Lead
4. Use previous similar tests as reference

---

**Built for Consistent QA Scoring**  
*Last Updated: 2026-05-07*
