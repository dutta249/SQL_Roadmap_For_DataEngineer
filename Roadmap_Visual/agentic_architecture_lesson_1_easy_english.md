# Agentic Architecture & Orchestration

## Lesson 1: Agentic Loop Lifecycle --- `stop_reason` and Tool Results

> **In simple words:** An AI agent receives a task, decides whether it
> needs a tool, uses that tool, reads the result, and decides what to do
> next. It repeats this process until it finishes or needs special
> handling.

------------------------------------------------------------------------

## 1. What You Will Learn

By the end of this lesson, you should be able to:

-   Explain the five steps in a client-side agentic loop.
-   Understand how `stop_reason` controls the loop.
-   Explain the difference between `tool_use` and `tool_result`.
-   Keep tool calls and their results in the conversation history.
-   Understand the difference between an **Agent** and a **Workflow**.
-   Avoid common mistakes when deciding when an agent should stop.

## 2. What Is an Agentic Loop?

An **agentic loop** is a repeated process in which an AI model decides
what action to take next.

For example, imagine you ask Claude:

> Check my server logs, find the errors, and help me fix them.

Claude might:

1.  Ask your application to read the log files.
2.  Read the returned logs.
3.  Notice an error.
4.  Decide to inspect a configuration file.
5.  Ask your application to run another tool.
6.  Read the new result.
7.  Decide whether another action is needed.
8.  Give you the final answer.

The process repeats because each result can change what Claude decides
to do next.

### The important roles

  -----------------------------------------------------------------------
  Part                                Responsibility
  ----------------------------------- -----------------------------------
  Claude                              Decides what action is needed and
                                      requests tools.

  Your application                    Executes the requested tools and
                                      sends their results back.

  Tool                                Performs the actual operation, such
                                      as reading a file or running a
                                      command.
  -----------------------------------------------------------------------

**Important:** Claude does not automatically execute your application's
code. It sends a structured tool request. Your application must execute
that request and return the result.

------------------------------------------------------------------------

## 3. The Five Steps of a Client-Side Agentic Loop

A typical client-side loop has five steps.

### Step 1: Send a request

Your application sends Claude:

-   The user's request.
-   The conversation history.
-   The available tool definitions.

### Step 2: Claude requests a tool

Claude responds with `stop_reason = "tool_use"` and one or more
`tool_use` blocks.

A `tool_use` block tells your application which tool Claude wants to run
and what input to provide.

### Step 3: Execute the tool

Your application runs the requested operation.

For example, it might run a shell command, read a file, or call an API.

### Step 4: Return the result

Your application formats the output as a `tool_result` block and sends
it back to Claude.

### Step 5: Repeat or finish

Claude reads the result and decides what to do next.

-   If `stop_reason` is `tool_use`, execute the requested tool and
    continue.
-   For any other `stop_reason`, exit the current loop and handle that
    result appropriately.

### Flow diagram

``` text
User sends a task
       |
       v
Application sends request to Claude
       |
       v
Claude responds
       |
       v
Is stop_reason == "tool_use"?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Run tool   Exit loop and
   |       handle response
   v
Send tool_result to Claude
   |
   v
Claude decides what to do next
   |
   +------ Repeat
```

------------------------------------------------------------------------

## 4. Understanding `stop_reason`

`stop_reason` is a field in Claude's API response. It tells your
application why Claude stopped generating that response.

Your application should use this field to control the agentic loop.

  ---------------------------------------------------------------------------------
  `stop_reason`                     Meaning                 What your application
                                                            should do
  --------------------------------- ----------------------- -----------------------
  `tool_use`                        Claude wants to use a   Execute the requested
                                    tool.                   tool, return its
                                                            result, and continue.

  `end_turn`                        Claude finished its     Use the response and
                                    response naturally.     finish the loop.

  `max_tokens`                      The response reached    Handle the incomplete
                                    the configured token    response; increase the
                                    limit.                  limit or continue where
                                                            appropriate.

  `pause_turn`                      A server-tool turn was  Follow the documented
                                    paused after reaching   continuation process.
                                    its limit.              

  `refusal`                         Claude declined the     Handle the refusal and
                                    request.                any applicable refusal
                                                            details.

  `model_context_window_exceeded`   The model's context     Treat the response as
                                    window was exceeded.    incomplete; reduce or
                                                            compact the context
                                                            before continuing.
  ---------------------------------------------------------------------------------

### The main rule

``` python
if response.stop_reason == "tool_use":
    # Execute the requested tools and continue
else:
    # Exit the current loop and handle the response
```

**Remember:**

-   `tool_use` means **continue the tool cycle**.
-   `end_turn` means **Claude has finished naturally**.
-   Other values also leave the normal tool loop, but they do not
    necessarily mean the task succeeded.

A task does not need to use a tool before Claude can finish. If Claude
can answer directly, it may return `end_turn` on the first request.

------------------------------------------------------------------------

## 5. What Are `tool_use` and `tool_result`?

These blocks connect Claude's decisions with your application's tool
execution.

### `tool_use`: Claude requests an action

A tool request contains:

-   `id`: A unique ID for this tool request.
-   `name`: The tool Claude wants to use.
-   `input`: The input arguments for that tool.

For example, Claude might request a tool named `list_files` with a
directory path.

### `tool_result`: Your application returns the output

Your application executes the requested tool and sends the result back.

The result must contain the same tool request ID in `tool_use_id`.

Example:

``` json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_example123",
      "content": "file1.txt\nfile2.txt\ninstall.sh"
    }
  ]
}
```

The ID connects the result to the correct tool request.

### What if the tool fails?

Send the error back as a tool result and set `is_error` to `true`.

This allows Claude to understand the failure. It may explain the problem
or decide to try another action.

------------------------------------------------------------------------

## 6. Why Conversation History Matters

After a tool runs, your application must send Claude the correct
conversation history.

The next request needs three things:

1.  The original messages.
2.  Claude's complete previous response, including its `tool_use`
    blocks.
3.  A user message containing the matching `tool_result` blocks.

### Correct message sequence

``` text
1. User message:
   "Check the files in this directory."

2. Assistant message:
   Claude's complete response, including tool_use.

3. User message:
   tool_result with the matching tool_use_id.

4. Next API request:
   Send the conversation history again.
```

If Claude requested multiple tools, provide one matching result for
every `tool_use` block.

If a result is missing, the API can reject the next request because a
tool request has no matching result.

### Important mistake to avoid

Do not replace the tool result with only a normal text summary. Do not
remove the assistant's original tool request.

Also, do not add an ordinary text block after the `tool_result` blocks
in the same continuation message. Follow the required message structure.

**Why?** Claude needs the original tool request and its matching result
to understand what happened and decide what to do next.

------------------------------------------------------------------------

## 7. Agent vs Workflow

This is one of the most important concepts in agentic architecture.

### What is a Workflow?

A workflow follows steps that the developer has already defined.

Example:

``` text
Step 1: Read server logs
Step 2: Search for errors
Step 3: Restart the service
Step 4: Check service status
```

The sequence is decided in advance.

### What is an Agent?

An agent uses the current situation and previous tool results to decide
its next action.

Example:

``` text
Step 1: Read server logs
Step 2: Claude finds an error
Step 3: Claude decides to inspect the configuration
Step 4: Claude requests another tool
Step 5: Application runs the tool
Step 6: Claude reads the result
Step 7: Claude decides whether another action is needed
```

The next action is decided dynamically by Claude.

### Comparison

  -----------------------------------------------------------------------
  Workflow                            Agent
  ----------------------------------- -----------------------------------
  Follows predefined steps.           Decides the next action
                                      dynamically.

  Usually follows a fixed sequence.   Can change its approach based on
                                      results.

  Developer defines the process.      The model directs its tool usage.

  Useful for predictable tasks.       Useful when the next step is not
                                      known in advance.
  -----------------------------------------------------------------------

### Easy way to remember

-   **Workflow:** Follow the planned instructions.
-   **Agent:** Understand the result and decide what to do next.

Neither is always better. Workflows are useful when the task is
predictable. Agents are useful when the task needs flexible decisions.

### What is the tool-use contract?

Your application defines:

-   Which tools are available.
-   What each tool does.
-   What input each tool accepts.

Claude decides when and how to request those tools.

Your application executes the request and returns the result.

That agreement is the **tool-use contract**.

------------------------------------------------------------------------

## 8. Three Termination Mistakes to Avoid

Termination means deciding when the agent should stop.

There are three common mistakes.

### Mistake 1: Reading natural language to decide when to stop

Do not search Claude's text for phrases such as:

``` text
"I'm done"
"Task completed"
"Finished"
```

Why is this wrong?

Claude may write a sentence and still request another tool in the same
response.

Use the structured `stop_reason` field instead of searching natural
language.

### Mistake 2: Using a fixed iteration limit as the main stopping rule

For example:

``` python
for i in range(5):
    run_agent()
```

Why is this wrong?

Some tasks need only one or two tool calls. Other tasks may need more
than five.

A fixed limit can stop the agent while `stop_reason` is still
`tool_use`. The task may remain incomplete.

**Correct approach:** Use `stop_reason` to control normal completion.
Keep an iteration limit only as a safety measure to prevent an endless
loop.

### Mistake 3: Stopping whenever Claude returns text

Claude can return text and a tool request in the same response.

Example:

``` text
"I found an error. Let me inspect the configuration."
```

The response may also contain a `tool_use` block.

If `stop_reason` is `tool_use`, your application must run the tool even
when text is present.

**Correct approach:** Check `stop_reason`, not whether text exists.

------------------------------------------------------------------------

## 9. Simplified Python Example

The following example demonstrates the main loop structure. It is
teaching code, not a complete production implementation.

``` python
while True:

    response = claude.messages.create(
        model="claude-model",
        messages=messages,
        tools=tools
    )

    if response.stop_reason == "tool_use":

        results = []

        for block in response.content:

            if block.type == "tool_use":

                result = execute_tool(
                    block.name,
                    block.input
                )

                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result
                })

        # Keep Claude's complete response in history.
        messages.append({
            "role": "assistant",
            "content": response.content
        })

        # Send tool results in a user message.
        messages.append({
            "role": "user",
            "content": results
        })

    else:
        print("Response:", response.content)
        break
```

### What does this code do?

1.  Sends the conversation to Claude.
2.  Checks the `stop_reason`.
3.  If it is `tool_use`, finds the requested tools.
4.  Executes each tool.
5.  Creates matching `tool_result` blocks.
6.  Adds Claude's response and the results to the history.
7.  Sends another request.
8.  If the response is not `tool_use`, exits the loop.

A production implementation should handle every exit reason, tool
execution errors, safety limits, and any required continuation logic
separately.

------------------------------------------------------------------------

## 10. Exam-Focused Questions and Answers

### Q1. Who decides which tool to use next in an agentic system?

**Answer:** Claude decides which tool to use and when. The application
executes the requested tool.

### Q2. Which `stop_reason` keeps the normal client-side agentic loop running?

**Answer:** `tool_use`.

### Q3. What does `end_turn` mean?

**Answer:** Claude has finished its response naturally. The loop is
complete.

### Q4. What is the purpose of `tool_use_id`?

**Answer:** It connects a `tool_result` to the correct `tool_use`
request.

### Q5. What should be included in the next request after a tool runs?

**Answer:** The original messages, Claude's complete assistant response,
and a user message containing the matching tool results.

### Q6. What is the main difference between an Agent and a Workflow?

**Answer:** A workflow follows predefined code paths. An agent
dynamically decides its next action.

### Q7. Why is a fixed iteration limit a poor primary stopping rule?

**Answer:** The agent may need more iterations to finish. A fixed limit
can stop it while it still needs to use tools.

### Q8. Can Claude return text and a tool request in the same response?

**Answer:** Yes. If `stop_reason` is `tool_use`, the application must
execute the requested tool.

### Q9. Does every task need at least one tool call?

**Answer:** No. Claude can answer directly and return `end_turn` on its
first response.

### Q10. What should happen if a tool execution fails?

**Answer:** Return the error in a `tool_result` block and set `is_error`
to `true`, so Claude can respond to the failure.

------------------------------------------------------------------------

## 11. Quick Revision Sheet

  -----------------------------------------------------------------------
  Concept                             Remember this
  ----------------------------------- -----------------------------------
  Agentic Loop                        Request → Tool → Result → Repeat

  `tool_use`                          Claude requests a tool

  `tool_result`                       Application returns the tool output

  `tool_use_id`                       Connects a result to its request

  `stop_reason`                       Controls the normal loop

  `end_turn`                          Claude finished naturally

  Agent                               Model decides the next action

  Workflow                            Developer defines the steps

  Tool-use contract                   Application defines tools; Claude
                                      requests them

  Iteration limit                     Safety measure, not the main
                                      completion rule

  Conversation history                Must preserve tool requests and
                                      matching results
  -----------------------------------------------------------------------

### Five points to remember for the exam

1.  Only `tool_use` continues the normal tool-execution loop.
2.  Every tool request needs a matching tool result.
3.  Keep Claude's complete tool-use response in the conversation
    history.
4.  An Agent decides its next action dynamically; a Workflow follows
    predefined steps.
5.  Never use text, a fixed iteration count, or the presence of
    assistant text as the primary completion signal.

------------------------------------------------------------------------

## 12. Self-Test

Try answering these without looking at the lesson.

1.  What are the five steps of a client-side agentic loop?
2.  What happens when `stop_reason` is `tool_use`?
3.  Why must `tool_use_id` match?
4.  What is the difference between an Agent and a Workflow?
5.  Why should a fixed iteration limit be only a safety mechanism?
6.  Can Claude finish without calling any tools?
7.  What should your application do if Claude returns both text and a
    `tool_use` block?

**If you can explain these seven questions in your own words, you
understand the main concepts of this lesson.**
