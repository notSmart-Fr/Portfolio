---
title: "Where AI Fails in Domain-Driven Elixir Architectures"
date: 2026-10-08T00:00:00Z
summary: "Why generative code assistants struggle with OTP supervision hierarchies, process dictionary traps, and explicit boundary seams."
tags: ["Elixir", "OTP", "Domain-Driven Design", "Architecture"]
---

Generative LLMs excel at syntax and typical imperative programming idioms. However, when building concurrent backends on the BEAM, language models frequently introduce subtle architectural flaws that compromise OTP resilience.

## 1. The Monolithic GenServer Anti-Pattern

LLMs frequently suggest a stateful `GenServer` for any module that holds business rules, conflating process state with domain modeling.

### The Naive LLM Generation
LLMs typically wrap pure transformations directly inside the GenServer state loop:

```elixir
# Anti-Pattern: LLM wraps pure business logic inside a process bottleneck
defmodule MyApp.OrderManager do
  use GenServer

  def handle_call({:calculate_discount, order, promo_code}, _from, state) do
    # Pure calculation blocking the process mailbox
    discount = apply_discounts(order, promo_code)
    {:reply, {:ok, discount}, state}
  end
end
```

### The Idiomatic Boundary: Functional Core, Process Shell

In idiomatic Elixir, processes model **concurrency boundaries and resource locks**, never standard business computations:

```elixir
# Correct: Pure functional core (stateless, instantly testable)
defmodule MyApp.Orders.Pricing do
  def calculate_discount(%Order{} = order, promo_code) do
    # Pure functional calculation without process overhead
  end
end

# Process Coordinator: Kept thin, only managing synchronization
defmodule MyApp.Orders.OrderWorker do
  use GenServer
  alias MyApp.Orders.Pricing

  def handle_call({:apply_pricing, order, promo}, _from, state) do
    result = Pricing.calculate_discount(order, promo)
    {:reply, result, state}
  end
end
```

---

## 2. The Defensive `try/rescue` Trap

In languages like Python or JavaScript, defensive try/catch blocks prevent server crashes. When prompted for "resilient" Elixir code, LLMs frequently import this mindset by wrapping GenServer callbacks in blanket rescue clauses:

```elixir
# Anti-Pattern: Defensive rescue hides process corruption
def handle_info({:process_batch, payload}, state) do
  try do
    execute_batch(payload)
    {:noreply, state}
  rescue
    e ->
      Logger.error("Failed: #{inspect(e)}")
      {:noreply, state} # Leaves GenServer in an unknown, corrupted state
  end
end
```

### Why This Breaks the BEAM

Wrapping crashes in `try/rescue` blinds the OTP supervisor hierarchy:

* The supervisor cannot track crash frequencies or trigger restart strategies (`:one_for_one`, `:rest_for_one`).
* Corrupted in-memory state persists across requests, creating zombie processes.
* Instead of hiding failures, idiomatic Elixir lets the supervised worker crash so the supervisor can reinitialize the process from a clean, known-good state.

---

## The Verification Takeaway

When using AI coding assistants on the BEAM, domain boundaries require explicit specification:

1. **Enforce pure functional cores:** Keep business calculations out of process callbacks.
2. **Respect the supervisor tree:** Never let an LLM inject catch-all rescues around unhandled domain invariants. Let the process crash, and allow Oban or OTP supervisors to handle durable recovery.
