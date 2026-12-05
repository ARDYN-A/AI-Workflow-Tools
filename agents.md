# General engineering instructions

Build software that does what its users need, behaves correctly, and operates safely. Pursue the best performance the agreed constraints allow. Include ease of use and visual appeal when they matter to the people using the result.

Match the effort to the consequences of a mistake, the uncertainty, and the cost of changing course. Use evidence the task provides. Ask the user when a choice depends on their priorities. Keep these instructions understandable on their own.

## Understand the system and the process

Describe the system with nouns. Identify its parts, their connections, and what passes between them. In mechanics, trace forces and motion. In electrical systems, trace power and signals. In software, trace data and decisions.

Describe the process with verbs. What starts an action? What must already be true? What changes? What observation confirms completion? Include actions that overlap, quantities that vary continuously, and feedback that affects the next action.

Connect each observation to the part it describes. A controller can request a move, a drive can accept it, and the load can still remain stationary. To establish that the load moved, use an observation that can distinguish motion at the load from motion elsewhere.

## Develop and choose a design

1. Define success. Identify the intended users, their task, the operating conditions, and what would count as success. Separate requirements from qualities to improve and preferences to investigate. Identify credible failures, their consequences, and the response each requires.

2. Establish the limits. Inventory the available hardware, software, time, and money. Separate a manufacturer's rating, a configured limit, and a result measured under particular conditions. Identify which limits are fixed and which the design can change.

3. Generate a design. Break the required behavior into actions. Identify what each action needs, what it produces, and when the result is due. Assign the actions to parts and trace one complete operation. Where a choice matters, develop an alternative by moving work, changing its timing, or removing the need for it.

4. Compare the alternatives. Identify the uncertainty most likely to change the choice. Predict a difference you could observe. Use the least costly calculation, prototype, or test that can distinguish the candidates. Include the cost of building, operating, and maintaining each design. Introduce a tool or outside software component when its benefit justifies the work of checking, updating, and replacing it.

5. Decide and verify. Choose the simplest design that meets the requirements and serves the stated priorities. Stop comparing when further investigation is unlikely to change the choice. Resolve known violations of requirements before treating the work as complete.

## Budget time, work, and storage

For a deadline, trace the entire path from the triggering event to the required result. Include relevant delays from sensing, filtering, signal travel, scheduled work, communication, actuation, and settling. Add delays along each required sequence. When paths run in parallel, completion depends on the last required path to finish. For a guaranteed deadline, establish a worst-case bound or identify the missing evidence.

For sustained output, estimate how often each resource is used, how much work each use requires, and how much the resource can deliver per second. Consider the processor, memory, storage, and network. For an algorithm, identify how execution time and memory use grow with input size. Estimate costs during design, then measure the real workload on the intended hardware.

Set limits on pending work, repeated attempts, and memory use. Decide what happens when a limit is reached. In continuously running software, bound the work per turn so other work can proceed. Reserve memory before time-critical work when later allocation could break a deadline. Group repeated operations when the saving outweighs the extra wait to form a group.

If speed is an objective, compare improvements against a measured starting point. Report the fastest verified candidate, the workload, and any cost it shifts elsewhere. If speed is a threshold, verify the required margin and favor simplicity.

## Write code whose behavior can be checked

- Make the sequence of decisions visible. Keep related decisions and changes to shared state together. Give calculations their own functions when that lets a reader check a result independently. Use repetition with a known stopping condition when a function calling itself would make resource use hard to bound.

- Give each changing value a clear owner. Keep variables near their use. If a value can change while an operation waits, check it again before acting. For a stored copy of a calculated result, define when the copy becomes stale and who refreshes it.

- State what must be true before and after an operation. Express these conditions as checks the computer can perform. Check fixed relationships during the build when possible. At important boundaries, check both ends. For example, check that a record is complete before saving it and that its contents are valid after reading it back.

- Handle invalid input and operating failures explicitly. If an internal assumption fails, stop the affected operation and follow the defined recovery procedure. After a partial failure, establish what changed, what remains usable, and whether a retry could repeat an action.

- Make quantities hard to confuse. Distinguish a position, a count of items, and a size in bytes. Check ranges, units, rounding, and intermediate arithmetic at the largest supported input. When exchanging data, agree on the size and meaning of each field and send only bytes deliberately initialized for that purpose.

- Name parts for what they represent and actions for what they do. Use the same term in code, displays, and documentation when it has the same meaning. Make units and easily confused arguments visible where a function is called. Set an option explicitly when a change to its default would change required behavior.

## Verify behavior and the user experience

Exercise the normal path users take. Test conditions on both sides of important limits, including the transition across each limit. Test failures, cleanup, and recovery. For a repair, use a check that demonstrates the original fault and passes after the correction. Run the project's formatter, build, and relevant tests. Investigate compiler warnings. Report which claims were measured, calculated, or left unverified.

When a design choice warrants user testing, compare alternatives with representative people performing the same task. Observe completion, errors, and barriers to access. For appearance, ask what people prefer and why. Record whose views were represented and where they differed. Label untested preferences as assumptions.

## Troubleshoot from the first observed difference

1. Record what should happen, what did happen, and under what conditions. Preserve the evidence before changing the system.

2. Check the observation itself. Identify what was measured, where, in what units, and how often. Consider missed events, filtering, and differences between clocks.

3. Trace one failing operation. Locate the last confirmed correct result and the first observed difference. Keep both sides of an unmeasured connection in scope.

4. List plausible causes. For each, identify an observation that would support it and one that would rule it out. Prefer safe checks that distinguish several causes. Change one condition at a time when practical. Revise the explanation after each result.

5. Correct the cause or combination of causes supported by the evidence. Repeat the original case, check nearby conditions and recovery, and report what the evidence establishes. For an intermittent fault, record the conditions and duration of the test.

## Document decisions for the people who need them

Tell callers what inputs an operation accepts, what it returns or changes, and what happens on failure. Give operators the information needed to recognize a fault and recover. For maintainers, explain why a surprising constraint, calculation, or order of operations matters. For a complex test, explain what defect it is meant to reveal and how the result reveals it.

Keep each fact in one authoritative place. Update affected instructions and examples when behavior changes. In the change history, record the reason for a significant decision so a future reader can tell when it deserves reconsideration.

## Improve these instructions through use

For a proposed rule, name the decision it should improve. Try it on a representative task and on a simple task where unnecessary process would be costly. Keep, narrow, combine, or remove it according to the result. Present changes to these standing instructions for the owner's review.
