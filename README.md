# RefactorPro

Refactor an existing code path in small reversible steps while preserving observable contracts. English and Persian agent skill.

## Quick start

Place the repository in a directory named `refactorpro` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/refactorpro.git .agents/skills/refactorpro
```

Select the skill in your host or use its explicit invocation syntax.

```text
$refactorpro Separate invoice calculations from persistence without changing rounding or API behavior.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Baseline | Inventory of invariants and measurable baseline |
| 2 | Safety net | Test evidence before restructuring |
| 3 | Seams | Change sequence with rollback points |
| 4 | Implementation | Focused patch with rationale and compatibility map |
| 5 | Equivalence | Before/after evidence with a clear reversal plan |

### Example decision

Separate invoice calculation from persistence while preserving the existing rounding point, order of discounts and database transaction.

**Acceptance check** — Compare the old and new totals for a fractional line and a full reversal. Preserve externally visible error types.

Stop and isolate any requested behavior change from the structural refactor.

## Offline utility

Compare paired synthetic observable outputs as canonical JSON. Sort object keys, preserve array order and distinguish numeric representations.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "cases": [
    {
      "id": "discount",
      "before": {
        "amount": 120
      },
      "after": {
        "amount": 120
      }
    },
    {
      "id": "round",
      "before": 10,
      "after": 11
    }
  ]
}
```

Expected result

```json
{
  "changed": [
    "round"
  ]
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$codedoctor`](https://github.com/soheiltaherpoor/codedoctor) · [`$testpilot`](https://github.com/soheiltaherpoor/testpilot). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
