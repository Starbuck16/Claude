# MCP Server Evaluation Guide

Comprehensive guide for creating high-quality evaluations to test MCP server effectiveness.

---

## Table of Contents

1. [Overview](#overview)
2. [Why Evaluations Matter](#why-evaluations-matter)
3. [Evaluation Creation Process](#evaluation-creation-process)
4. [Question Guidelines](#question-guidelines)
5. [Answer Verification](#answer-verification)
6. [XML Format Specification](#xml-format-specification)
7. [Example Evaluations](#example-evaluations)
8. [Running Evaluations](#running-evaluations)
9. [Quality Checklist](#quality-checklist)

---

## Overview

Evaluations test whether LLMs can effectively use your MCP server to answer realistic, complex questions. A good evaluation validates that your server enables real-world tasks.

**Purpose**: Verify that agents can:
- Discover and use the right tools
- Compose multiple operations
- Handle pagination and filtering
- Extract relevant information
- Arrive at correct answers

---

## Why Evaluations Matter

### Quality Indicators

**Good evaluations reveal**:
- Tool discoverability issues
- Missing functionality
- Confusing tool descriptions
- Poor error messages
- Pagination problems
- Performance bottlenecks

**Strong evaluation results indicate**:
- Tools are well-named and discoverable
- Descriptions are clear and complete
- Operations compose naturally
- Error messages guide agents effectively
- Server enables real-world tasks

### Beyond Simple Tests

Simple tests check if tools work. Evaluations check if tools enable real-world tasks.

**Simple test**:
- Question: "What is issue #123?"
- Requires: Single tool call
- Tests: Basic functionality

**Good evaluation**:
- Question: "Which open issue in the 'bugs' milestone has been open longest without activity?"
- Requires: Multiple tool calls, filtering, sorting, comparison
- Tests: Tool composition, agent reasoning, real-world usage

---

## Evaluation Creation Process

### Step 1: Tool Inspection

**List all available tools** and understand their capabilities.

```
Tools available:
- github_get_issue: Get single issue by number
- github_list_issues: List issues with filters (state, labels, assignee, etc.)
- github_search_issues: Search issues across repository
- github_get_milestone: Get milestone details
- github_list_milestones: List milestones
- github_get_comments: Get issue comments
```

**Identify capabilities**:
- What data can be retrieved?
- What filters are available?
- What pagination options exist?
- What operations can be composed?

### Step 2: Content Exploration

**Use READ-ONLY operations** to explore available data.

```
1. List repositories
2. List issues in main repository
3. Check what labels exist
4. Check what milestones exist
5. Examine issue structure
6. Check comment structure
```

**Key observations**:
- What actual data is available?
- What patterns exist in the data?
- What interesting relationships can be explored?
- What realistic questions could be asked?

### Step 3: Question Generation

**Create 10 complex, realistic questions** based on exploration.

**Good questions**:
- Require multiple tool calls (3-10+ operations)
- Involve filtering, sorting, or comparison
- Reflect real use cases
- Have verifiable answers
- Are independent of each other

**Bad questions**:
- Single tool call ("What is issue #123?")
- Trivial operations ("How many open issues?")
- Unrealistic scenarios ("Find the issue with exactly 47 comments")
- Dependent on previous questions

### Step 4: Answer Verification

**Solve each question yourself** using the MCP server.

**Process**:
1. Use the tools to find the answer
2. Document the tool calls needed
3. Verify the answer is correct
4. Ensure answer won't change over time
5. Confirm answer is verifiable by string comparison

**Document tool calls**:
```
Question: Which label appears on the most issues?

Tool calls:
1. github_list_labels() → Get all labels
2. For each label:
   - github_search_issues(label=X, state=all) → Count issues
3. Compare counts → Identify max

Answer: "bug" (appears on 47 issues)
```

---

## Question Guidelines

### Requirements

Every question must be:

1. **Independent**: Not dependent on other questions
2. **Read-only**: Only non-destructive operations required
3. **Complex**: Requiring multiple tool calls and exploration
4. **Realistic**: Based on real use cases
5. **Verifiable**: Single, clear answer
6. **Stable**: Answer won't change over time

### Complexity Guidelines

**Target complexity**: 3-10+ tool calls

**Good complexity patterns**:
- List + filter + sort + select
- Search + explore + compare + identify
- Aggregate + analyze + rank
- Multiple searches + intersection + analysis

**Example progression**:

**Too simple** (1 call):
```
"What is the title of issue #123?"
→ github_get_issue(123)
```

**Better** (3-5 calls):
```
"Which open issue has the most comments?"
→ github_list_issues(state=open)
→ github_get_comments(issue_X) for each
→ Compare counts
```

**Good** (5-10 calls):
```
"Which contributor has created the most issues labeled 'bug' in the last 6 months?"
→ github_list_issues(label=bug, since=date)
→ Paginate through all results
→ Aggregate by author
→ Count and compare
```

**Excellent** (10+ calls):
```
"What percentage of issues labeled 'enhancement' were closed within 30 days of creation, and who was the most active closer?"
→ github_search_issues(label=enhancement, state=closed)
→ Paginate through results
→ For each issue: calculate days open
→ Filter by ≤30 days
→ Calculate percentage
→ Aggregate by closer
→ Identify most active
```

### Realistic Use Cases

Base questions on real scenarios developers would care about.

**Good examples**:
- "Which bugs have been open longest without any comments?"
- "Who is the most active contributor in the last month?"
- "What percentage of issues are closed within a week?"
- "Which label has the highest close rate?"
- "What's the average time to first response on issues?"

**Bad examples**:
- "How many issues have titles starting with 'Q'?" (unrealistic)
- "Find the issue with exactly 7 labels" (arbitrary)
- "What is issue #42?" (too simple)

### Answer Formats

**Good answer formats**:
- Specific values: "bug" (label name)
- Numbers: "47" (count)
- Percentages: "73.5%" (calculated value)
- Names: "octocat" (username)
- Dates: "2024-01-15" (ISO format)
- Titles: "Fix authentication error" (issue title)

**Bad answer formats**:
- Lists of values (hard to verify)
- Prose descriptions (ambiguous)
- Approximations ("about 50")
- Ranges ("between 40 and 50")

### Stability Considerations

Ensure answers won't change over time.

**Stable questions**:
- Use specific timeframes: "in 2023"
- Reference closed/archived data
- Ask about historical patterns
- Use relative comparisons within a snapshot

**Unstable questions** (avoid):
- "How many open issues?" (changes constantly)
- "Who created the most recent issue?" (changes)
- "What's the average response time?" (changes)

**Making questions stable**:

❌ Unstable:
```
"How many issues are currently open?"
```

✅ Stable:
```
"How many issues were created in January 2024?"
```

❌ Unstable:
```
"Which issue has the most comments?"
```

✅ Stable:
```
"Which closed issue from 2023 has the most comments?"
```

---

## Answer Verification

### Manual Verification Process

1. **Use the MCP server** to answer the question
2. **Document each tool call** and its result
3. **Record the final answer** exactly as it should appear
4. **Verify uniqueness**: Only one correct answer exists
5. **Verify stability**: Answer won't change
6. **Verify format**: Answer can be string-compared

### Example Verification

**Question**: "Which label appears most frequently on closed issues from 2023?"

**Verification process**:

```
1. List all labels
   → github_list_labels()
   → Result: ["bug", "enhancement", "documentation", ...]

2. For each label, count closed issues from 2023
   → github_search_issues(
       label=bug,
       state=closed,
       closed_range=2023-01-01..2023-12-31
     )
   → Result: 47 issues

   → github_search_issues(
       label=enhancement,
       state=closed,
       closed_range=2023-01-01..2023-12-31
     )
   → Result: 32 issues

   [Continue for all labels...]

3. Compare counts
   → bug: 47
   → enhancement: 32
   → documentation: 18
   → ...

4. Identify maximum
   → "bug" with 47 issues

Answer: "bug"
```

**Verification checklist**:
- ✅ Answer is specific: "bug"
- ✅ Answer is verifiable: Can be string-compared
- ✅ Answer is stable: Historical data won't change
- ✅ Answer is unique: Clear maximum value
- ✅ Process is documented: Tool calls recorded

### Common Verification Issues

**Issue**: Multiple valid answers
```
Question: "Which issue has high priority?"
Problem: Multiple issues may have high priority
Fix: Ask for specific superlative ("highest", "most", "first")
```

**Issue**: Answer changes over time
```
Question: "How many open issues?"
Problem: Number changes constantly
Fix: Use historical timeframe ("created in 2023")
```

**Issue**: Ambiguous answer format
```
Question: "What are the most common labels?"
Problem: Plural implies list, hard to verify
Fix: Ask for single item ("most common label")
```

**Issue**: Calculation ambiguity
```
Question: "What's the average response time?"
Problem: Could be mean, median, or rounded
Fix: Be specific ("mean response time in hours, rounded to 1 decimal")
```

---

## XML Format Specification

### Basic Structure

```xml
<evaluation>
  <qa_pair>
    <question>The question text goes here</question>
    <answer>The exact answer goes here</answer>
  </qa_pair>
  <qa_pair>
    <question>Second question</question>
    <answer>Second answer</answer>
  </qa_pair>
  <!-- More qa_pairs... -->
</evaluation>
```

### XML Guidelines

**Question text**:
- Clear, complete, self-contained
- No references to other questions
- Specific about timeframes, filters, etc.
- Asks for single verifiable answer

**Answer text**:
- Exact answer only, no explanation
- Format for string comparison
- No approximations or ranges
- Consistent formatting

### Example XML

```xml
<evaluation>
  <qa_pair>
    <question>In the main repository, which label appeared most frequently on issues created in January 2024?</question>
    <answer>bug</answer>
  </qa_pair>

  <qa_pair>
    <question>How many issues labeled "enhancement" were closed in the first quarter of 2024 (January-March)?</question>
    <answer>23</answer>
  </qa_pair>

  <qa_pair>
    <question>Which contributor created the most issues labeled "bug" during 2023?</question>
    <answer>octocat</answer>
  </qa_pair>

  <qa_pair>
    <question>What percentage of issues created in 2023 were closed within 7 days? Round to one decimal place.</question>
    <answer>34.7%</answer>
  </qa_pair>

  <qa_pair>
    <question>Among issues closed in 2023, what was the median number of comments? If even count, use lower middle value.</question>
    <answer>5</answer>
  </qa_pair>

  <qa_pair>
    <question>Which milestone had the highest percentage of issues closed on time in 2023? Consider on time as closed before milestone due date.</question>
    <answer>v2.0</answer>
  </qa_pair>

  <qa_pair>
    <question>What was the longest time in days between issue creation and first comment for issues created in Q1 2024? Round down to nearest integer.</question>
    <answer>14</answer>
  </qa_pair>

  <qa_pair>
    <question>Which user closed the most issues labeled "critical" in 2023?</question>
    <answer>maintainer-bot</answer>
  </qa_pair>

  <qa_pair>
    <question>How many issues created in 2023 had no labels assigned at the time of creation?</question>
    <answer>67</answer>
  </qa_pair>

  <qa_pair>
    <question>What is the title of the issue created in February 2024 that has the most thumbs-up reactions?</question>
    <answer>Add dark mode support</answer>
  </qa_pair>
</evaluation>
```

---

## Example Evaluations

### Example 1: GitHub Issues MCP Server

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>

  <qa_pair>
    <question>In issues labeled "performance", which specific database operation was mentioned most frequently in issue titles during 2023?</question>
    <answer>SELECT</answer>
  </qa_pair>

  <qa_pair>
    <question>Among all closed pull requests merged in Q4 2023, which file extension appeared most frequently in the changed files?</question>
    <answer>.ts</answer>
  </qa_pair>

  <qa_pair>
    <question>Which contributor had the longest average time between creating an issue and making their first comment on that same issue in 2023? Calculate in days, round to nearest integer.</question>
    <answer>42</answer>
  </qa_pair>

  <qa_pair>
    <question>What percentage of issues labeled "bug" and created in 2023 were closed by someone other than the issue creator? Round to one decimal.</question>
    <answer>78.3%</answer>
  </qa_pair>

  <qa_pair>
    <question>Find the issue created in 2023 that has the most comments but was never assigned to anyone. What is its issue number?</question>
    <answer>1847</answer>
  </qa_pair>

  <qa_pair>
    <question>Which day of the week had the highest average number of issue creations in 2023? Use full day name.</question>
    <answer>Tuesday</answer>
  </qa_pair>

  <qa_pair>
    <question>Among issues with the "documentation" label created in 2023, what was the median time to closure in hours? Round to nearest integer.</question>
    <answer>168</answer>
  </qa_pair>

  <qa_pair>
    <question>Which repository in the organization had the highest ratio of closed to opened issues in 2023? Use repository name only, not full path.</question>
    <answer>core-utils</answer>
  </qa_pair>

  <qa_pair>
    <question>What is the title of the issue that received the most unique commenters (distinct users) in Q1 2024?</question>
    <answer>Proposal: New API versioning strategy</answer>
  </qa_pair>
</evaluation>
```

### Example 2: Slack MCP Server

```xml
<evaluation>
  <qa_pair>
    <question>In the #engineering channel, which user posted the most messages containing code blocks (triple backticks) during January 2024?</question>
    <answer>alice.developer</answer>
  </qa_pair>

  <qa_pair>
    <question>What percentage of messages in #general during Q1 2024 included at least one emoji reaction? Round to one decimal.</question>
    <answer>62.4%</answer>
  </qa_pair>

  <qa_pair>
    <question>Which channel had the highest average response time (time between initial message and first reply) in 2023? Calculate in minutes, round to nearest integer.</question>
    <answer>47</answer>
  </qa_pair>

  <qa_pair>
    <question>Among all direct messages sent in February 2024, which file type (.pdf, .docx, .png, etc.) was shared most frequently?</question>
    <answer>.pdf</answer>
  </qa_pair>

  <qa_pair>
    <question>In the #support channel, what was the median number of messages in a thread for threads started in 2023? If even count, use lower middle value.</question>
    <answer>7</answer>
  </qa_pair>

  <qa_pair>
    <question>Which user had the highest ratio of messages sent to reactions received in #random during 2023? Use username only.</question>
    <answer>bob.quiet</answer>
  </qa_pair>

  <qa_pair>
    <question>What time of day (hour in 24h format, 00-23) saw the most message activity across all channels in Q4 2023? Use UTC timezone.</question>
    <answer>14</answer>
  </qa_pair>

  <qa_pair>
    <question>In #announcements, what was the longest gap in days between consecutive messages during 2023? Round to nearest integer.</question>
    <answer>21</answer>
  </qa_pair>

  <qa_pair>
    <question>Which emoji was used most frequently as a reaction across all channels in January 2024? Use emoji shortcode format.</question>
    <answer>:thumbsup:</answer>
  </qa_pair>

  <qa_pair>
    <question>Among channels created in 2023, which one reached 100 members first? Use channel name without # prefix.</question>
    <answer>product-updates</answer>
  </qa_pair>
</evaluation>
```

---

## Running Evaluations

### Evaluation Scripts

Create scripts to run evaluations automatically.

**Python evaluation runner**:

```python
#!/usr/bin/env python3
"""
Run MCP server evaluations.

Usage:
    python run_evaluation.py evaluation.xml mcp-server-command
"""

import sys
import xml.etree.ElementTree as ET
import subprocess
import json

def load_evaluation(xml_path):
    """Load evaluation from XML file."""
    tree = ET.parse(xml_path)
    root = tree.getroot()

    qa_pairs = []
    for qa in root.findall('qa_pair'):
        question = qa.find('question').text
        answer = qa.find('answer').text
        qa_pairs.append({'question': question, 'answer': answer})

    return qa_pairs

def run_agent_on_question(question, mcp_server_command):
    """
    Run agent with MCP server to answer question.
    Returns the agent's answer as a string.
    """
    # This is a placeholder - implement based on your agent framework
    # Could use MCP client libraries or Claude API with MCP
    pass

def evaluate(xml_path, mcp_server_command):
    """Run evaluation and report results."""
    qa_pairs = load_evaluation(xml_path)

    results = []
    correct = 0
    total = len(qa_pairs)

    print(f"Running evaluation with {total} questions...\n")

    for i, qa in enumerate(qa_pairs, 1):
        print(f"Question {i}/{total}:")
        print(f"  {qa['question']}")

        agent_answer = run_agent_on_question(qa['question'], mcp_server_command)

        is_correct = agent_answer.strip() == qa['answer'].strip()
        if is_correct:
            correct += 1
            print(f"  ✓ CORRECT: {agent_answer}")
        else:
            print(f"  ✗ INCORRECT")
            print(f"    Expected: {qa['answer']}")
            print(f"    Got: {agent_answer}")

        results.append({
            'question': qa['question'],
            'expected': qa['answer'],
            'actual': agent_answer,
            'correct': is_correct
        })

        print()

    accuracy = (correct / total) * 100
    print(f"\nResults: {correct}/{total} correct ({accuracy:.1f}%)")

    return results, accuracy

if __name__ == '__main__':
    if len(sys.argv) != 3:
        print("Usage: python run_evaluation.py evaluation.xml mcp-server-command")
        sys.exit(1)

    xml_path = sys.argv[1]
    mcp_server_command = sys.argv[2]

    results, accuracy = evaluate(xml_path, mcp_server_command)

    # Optionally save detailed results
    with open('evaluation_results.json', 'w') as f:
        json.dump({
            'accuracy': accuracy,
            'results': results
        }, f, indent=2)
```

### Running the Evaluation

```bash
# Run evaluation
python run_evaluation.py github_evaluation.xml "npx mcp-server-github"

# View results
cat evaluation_results.json
```

### Interpreting Results

**High accuracy (>80%)**:
- Server is well-designed
- Tools are discoverable
- Descriptions are clear
- Error messages are helpful

**Medium accuracy (50-80%)**:
- Some tools may be hard to discover
- Some descriptions may be unclear
- Error handling could be improved
- May need more workflow tools

**Low accuracy (<50%)**:
- Major discoverability issues
- Missing critical functionality
- Unclear or incorrect descriptions
- Poor error messages

### Iterating Based on Results

**Common failure patterns**:

1. **Agent can't find right tool**
   - Fix: Improve tool names and descriptions
   - Fix: Add missing tools

2. **Agent uses wrong parameters**
   - Fix: Clarify parameter descriptions
   - Fix: Add examples in descriptions

3. **Agent gives up after errors**
   - Fix: Improve error messages with next steps
   - Fix: Add guidance in tool descriptions

4. **Agent can't compose operations**
   - Fix: Add workflow tools for common patterns
   - Fix: Improve tool output formats

---

## Quality Checklist

### Question Quality

- [ ] 10 questions created
- [ ] Each question is independent
- [ ] All questions use read-only operations
- [ ] Questions require 3+ tool calls
- [ ] Questions reflect realistic use cases
- [ ] All questions have single verifiable answers
- [ ] Answers are stable over time

### Answer Quality

- [ ] Each answer verified manually
- [ ] Tool call process documented
- [ ] Answer format is specific (not ambiguous)
- [ ] Answer can be string-compared
- [ ] No approximations or ranges
- [ ] Consistent formatting across answers

### XML Format

- [ ] Valid XML structure
- [ ] All questions in `<question>` tags
- [ ] All answers in `<answer>` tags
- [ ] Each pair in `<qa_pair>` wrapper
- [ ] Root element is `<evaluation>`
- [ ] No extra whitespace in answer tags

### Coverage

- [ ] Questions cover different tool types
- [ ] Questions test pagination
- [ ] Questions test filtering
- [ ] Questions test sorting/comparison
- [ ] Questions test aggregation
- [ ] Questions test error handling

---

## Advanced Techniques

### Multi-Step Reasoning Questions

Create questions requiring complex reasoning chains.

**Example**:
```xml
<qa_pair>
  <question>Among users who created at least 5 issues in 2023, which user had the highest percentage of their issues closed within 48 hours? Consider only issues created during business hours (9am-5pm UTC, Monday-Friday). Report username only.</question>
  <answer>fastfixer</answer>
</qa_pair>
```

**Requires**:
1. List all users
2. For each user, count issues created in 2023
3. Filter to users with ≥5 issues
4. For each qualifying user:
   - Get all their issues
   - Filter to business hours
   - Calculate closure time
   - Count closed within 48h
   - Calculate percentage
5. Compare percentages
6. Return username with highest

### Cross-Resource Questions

Create questions spanning multiple resource types.

**Example**:
```xml
<qa_pair>
  <question>Which milestone in 2023 had issues with the most total comments across all issues in that milestone?</question>
  <answer>v3.0-beta</answer>
</qa_pair>
```

**Requires**:
- List milestones
- For each milestone, list issues
- For each issue, count comments
- Aggregate by milestone
- Compare totals

### Temporal Analysis Questions

Create questions about patterns over time.

**Example**:
```xml
<qa_pair>
  <question>In which month of 2023 was the ratio of closed to created issues highest? Use three-letter month abbreviation (Jan, Feb, etc.).</question>
  <answer>Dec</answer>
</qa_pair>
```

**Requires**:
- For each month:
  - Count issues created
  - Count issues closed
  - Calculate ratio
- Compare ratios
- Identify maximum

---

## Summary

**Key Principles**:
1. Evaluations test real-world effectiveness
2. Questions should be complex and realistic
3. Answers must be verifiable and stable
4. Manual verification is essential
5. Results guide server improvements

**Success Criteria**:
- 10 high-quality questions created
- All answers verified manually
- Questions require multiple tool calls
- Questions reflect real use cases
- XML format is correct and complete

**Next Steps**:
1. Create evaluation file
2. Verify each answer manually
3. Run evaluation with agent
4. Analyze results
5. Iterate on server design based on failures

---

## Additional Resources

### Related Guides

- [MCP Best Practices](./mcp_best_practices.md) - Server design guidelines
- [Python Implementation Guide](./python_mcp_server.md) - Python server patterns
- [TypeScript Implementation Guide](./node_mcp_server.md) - TypeScript server patterns

### Example Evaluations

See examples in `/evaluations` directory (if available):
- `github_evaluation.xml` - GitHub MCP server eval
- `slack_evaluation.xml` - Slack MCP server eval
- `weather_evaluation.xml` - Weather API eval
