# Making and maintaining an agent

Moved out of `AGENTS.md` to keep that file under 30,000 bytes: these parts are read when an agent is made or upgraded, not in every session.

## Template Customization

### Creating a New Consultant Agent

**Step 1: Clone Template**
```bash
git clone https://github.com/aget-framework/template-consultant-aget.git my-{domain}-consultant-aget
cd my-{domain}-consultant-aget
```

**Step 2: Update version.json**
Change these fields and keep every other line:

| Field | New value |
|---|---|
| `agent_name` | the name of the folder |
| `domain` | your domain |
| `persona` | one of `teacher`, `mentor`, `consultant`, `guru`, `coach` |
| `created` | the date, as `YYYY-MM-DD` |

Keep `"instance_type": "template"` in this release: the tests of step 5 accept `"aget"` only together with folders and fields for internal state (`.aget/sessions/`, `write_scope` and others) that the template does not bring.

**Step 3: Customize AGENTS.md**
- Update "Project Context" section with domain specifics
- Add domain-specific examples to persona sections
- Keep advisory protocols intact
- Add specialized knowledge sources if applicable

**Step 4: Verify CLAUDE.md symlink**
```bash
ls -lh CLAUDE.md
readlink CLAUDE.md
```
The second command should print `AGENTS.md`.

**Step 5: Run Contract Tests** (they need `pytest` and PyYAML; the README's Quick Start shows how to get them)
```bash
python3 -m pytest tests/ -v
```

## Contract Test Requirements

All advisor agents must pass these tests (16 total):

### Identity Tests (`test_identity_contract.py` - 3 tests)
1. `test_identity_consistency_version_json_vs_manifest` - Version consistent across files
2. `test_identity_no_conflation_with_directory_name` - Agent name == directory name
3. `test_identity_persistence_across_invocations` - Stable identity fields

### Advisor-Specific Tests (`test_advisor_contract.py` - 7 tests)
4. `test_instance_type_valid` - "template" in a copy of this template; "aget" only with the internal-state folders and fields
5. `test_role_includes_advisor` - roles array includes "advisor"
6. `test_persona_declared` - Persona field exists (can be null in template)
7. `test_advisory_capabilities_read_only` - advisory_capabilities.read_only == true
8. `test_no_action_capabilities` - can_execute/can_modify/can_create all false
9. `test_persona_is_valid` - If set, persona must be from supported list
10. `test_supported_personas_list` - All 5 personas listed in supported_personas

### Wake Protocol Tests (`test_wake_contract.py` - 6 tests)
11. `test_wake_protocol_reports_agent_name` - Agent name reported
12. `test_wake_protocol_reports_version` - Version reported (X.Y.Z format)
13. `test_wake_protocol_reports_capabilities` - Capabilities reported if present
14. `test_wake_protocol_reports_domain` - Domain reported if present
15. `test_wake_displays_advisory_mode` - Advisory mode configuration validated
16. `test_wake_displays_persona` - Persona configuration validated

**Running Tests**:
```bash
# Run all contract tests
python3 -m pytest tests/test_*contract.py -v

# Run specific test file
python3 -m pytest tests/test_advisor_contract.py -v

# Expected: 16 passed
```

## Version Promotion Protocol

When upgrading advisor agent to new AGET version:

**Steps**:
1. Update `.aget/version.json`:
   - Change `aget_version` field
   - Add `migrated_to_vX.Y.Z` timestamp
   - Update persona_traits if schema changed
2. Run contract tests to verify compliance
3. Update AGENTS.md if breaking changes
4. Commit with standard message:
   ```
   release: Promote to vX.Y.Z production

   - Updated version.json
   - Contract tests passing
   - Persona configuration validated
   ```

## Configuration Size

#### Why Size Matters

Large configuration files (>40k characters) cause performance degradation:
- Visible processing delays ("Synthesizing..." indicator)
- Increased latency on all commands (wake up, wind down, etc.)
- Degraded user experience

**Performance correlation**:
| Size | Wake Latency | User Experience |
|------|--------------|-----------------|
| <25k | <0.5s | Excellent (immediate) |
| 25-35k | <1s | Fast (minimal delay) |
| 35-40k | 1-2s | Borderline noticeable |
| >40k | 2-3s | Noticeable delay (⚠️) |

#### Management Strategy

**Before adding features**:
```bash
# Check current size
current=$(wc -c < AGENTS.md)

# If approaching 35k, extract content first
if [ $current -gt 35000 ]; then
  echo "⚠️ Approaching limit: Extract content before adding"
fi
```

**What to extract** (priority order):
1. **Non-active personas** → `.aget/docs/personas/` (if instance uses single persona)
2. **Reference material** → `.aget/docs/frameworks/` (detailed knowledge bases)
3. **Detailed procedures** → `.aget/docs/protocols/` (keep quick reference inline)
4. **Examples** → `.aget/docs/examples/` (verbose interaction examples)

**What to keep inline**:
- Agent identity and active persona
- Core principles (short form)
- Wake/Wind Down protocols (frequently used)
- Role boundaries (CAN/CANNOT)
- Quick references (1-2 lines per concept)

#### Contract Test

Configuration size is validated by contract tests:
```bash
python3 -m pytest tests/test_configuration_size.py -v
```

Tests verify:
1. AGENTS.md < 40,000 characters (hard limit)
2. Warning if > 30,000 characters (approaching limit)
3. Documentation exists for overflow guidance
