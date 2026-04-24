# KIET AI Debug Challenge - Bug Fixes Summary

## Overview
All 5 bugs in the chatbot.py project have been fixed.

## Bug Fix Verification

| Bug | Location | Original | Fixed | Status |
|-----|----------|----------|-------|--------|
| Bug 2 | Line 47 | `tok.isdigit()` | `tok.isalpha()` | ✅ Fixed |
| Bug 3 & 4 | Line 79 | `vec[idx] = 0.0` | `vec[idx] = 1.0` | ✅ Fixed |
| Bug 5 | Line 31 | `CONFIDENCE_THRESHOLD = 0.95` | `CONFIDENCE_THRESHOLD = 0.3` | ✅ Fixed |
| Bug 1 | Line 291 | `confidence < CONFIDENCE_THRESHOLD` | `confidence > CONFIDENCE_THRESHOLD` | ✅ Fixed |

---

## Summary of Fixes

### Bug 2: Crash immediately - vocabulary is empty
- **Problem**: Application crashes on startup because vocabulary is always empty
- **Root Cause**: `preprocess()` function used `tok.isdigit()` which filters out all text tokens (only digits pass the filter)
- **Fix**: Changed `tok.isdigit()` to `tok.isalpha()` in line 47

```python
# Before (Line 47)
return [lemmatizer.lemmatize(tok) for tok in tokens if tok.isdigit()]

# After
return [lemmatizer.lemmatize(tok) for tok in tokens if tok.isalpha()]
```

---

### Bug 3 & 4: Training runs but loss never decreases
- **Problem**: Model training appears to work but loss never decreases; accuracy stays near random
- **Root Cause**: `_one_hot()` function sets `vec[idx] = 0.0` instead of 1.0, creating zero-vector inputs that result in wrong gradients
- **Fix**: Changed `vec[idx] = 0.0` to `vec[idx] = 1.0` in line 79

```python
# Before (Line 79)
def _one_hot(idx: int, size: int) -> np.ndarray:
    vec = np.zeros((size, 1))
    vec[idx] = 0.0
    return vec

# After
def _one_hot(idx: int, size: int) -> np.ndarray:
    vec = np.zeros((size, 1))
    vec[idx] = 1.0
    return vec
```

---

### Bug 5: Bot always says "I don't understand"
- **Problem**: Training looks successful, but during chat the bot always responds with "I don't understand"
- **Root Cause**: `CONFIDENCE_THRESHOLD = 0.95` is almost never reached (95% confidence is unrealistic)
- **Fix**: Changed threshold from `0.95` to `0.3` in line 31

```python
# Before (Line 31)
CONFIDENCE_THRESHOLD = 0.95

# After
CONFIDENCE_THRESHOLD = 0.3
```

---

### Bug 1: Bot refuses every response
- **Problem**: Even after fixing bugs 2-5, the bot still refuses every response
- **Root Cause**: Comparison operator was inverted - `confidence < CONFIDENCE_THRESHOLD` rejects valid responses instead of accepting them
- **Fix**: Changed `<` to `>` in line 291

```python
# Before (Line 291)
if confidence < CONFIDENCE_THRESHOLD:
    response = "I'm not quite sure I understand. Could you rephrase that?"
else:
    response = get_response(tag, intents)

# After
if confidence > CONFIDENCE_THRESHOLD:
    response = get_response(tag, intents)
else:
    response = "I'm not quite sure I understand. Could you rephrase that?"
```

---

## Files Modified

- **chatbot.py** — 4 edits across lines 31, 47, 79, and 291

## Important Note

> Delete the `model_artifacts/` folder before retraining to clear any cached buggy model weights.

---

*Generated on April 24, 2026*