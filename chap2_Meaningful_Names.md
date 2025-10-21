# clean-code-chapter-02-meaningful-names.md

## Chapter 2 — “Meaningful Names”

### 🧠 Core Idea

**Names are everywhere in software — they are the foundation of clarity.**
Choosing good names takes time, but saves far more than it costs. A good name reveals *why it exists, what it does,* and *how it is used.* If a name needs a comment to explain itself, it’s not a good name.

---

### 📘 Key Principles

#### 1. Reveal Intention

A name should clearly communicate intent.
It should answer:

* Why does this exist?
* What does it do?
* How is it used?
  If you need a comment to explain it, rename it.

---

#### 2. Avoid Disinformation

Don’t use misleading terms or ones that imply something else.

* Don’t call a group of accounts `accountList` unless it’s actually a list.
* Avoid names like lowercase `l` or uppercase `O` that can be confused with numbers.
* Slight name variations (`data1`, `data2`, `info3`) are confusing and meaningless.

---

#### 3. Make Meaningful Distinctions

Avoid meaningless noise words or number suffixes (`a1`, `a2`, `temp`, `var`).
If two names must be different, they should *mean* something different.

---

#### 4. Use Pronounceable Names

If you can’t say it, you can’t discuss it.
Names like `genymdhms` or `psrld` make collaboration harder.
Programming is a *social activity* — pronounceable names aid communication.

---

#### 5. Use Searchable Names

Short names like `i` or `n` are fine for small scopes, but not for constants or variables used widely.
Make names searchable — `MAX_CONNECTIONS` is far easier to find than `7`.

---

#### 6. Avoid Encoding

We no longer need prefixes like `m_` for members or `I` for interfaces.
Classes and functions should be small and clear enough that such encoding isn’t required.
Let context — not naming conventions — do the job.

---

#### 7. Avoid Mental Mapping

Readers shouldn’t have to translate your abbreviations or symbols in their heads.
Use domain terms they already know.
Favor clarity over cleverness.

---

#### 8. Follow Naming Conventions by Type

* **Classes/Objects** → Nouns or noun phrases (e.g., `Customer`, `Account`, `AddressParser`)
* **Methods** → Verbs or verb phrases (e.g., `save`, `deletePage`, `postPayment`)
* **Accessors/Mutators** → Use `get`, `set`, or `is` prefixes

---

#### 9. Don’t Be Cute

Avoid jokes or inside humor (`HolyHandGrenade`, `DoTheNeedful`).
Be clear, not clever. “Say what you mean, and mean what you say.”

---

#### 10. Pick One Word per Concept

Use consistent terminology for the same idea.
If one module uses `fetch`, don’t call it `get` or `retrieve` elsewhere.
Consistency improves predictability and reduces mental load.

---

#### 11. Use Solution Domain Names

It’s okay to use computer science terms like `Visitor`, `Factory`, or `Queue`.
Your readers are developers — they’ll recognize these.
Don’t oversimplify by avoiding technical language when it’s the clearest choice.

---

#### 12. Use Problem Domain Names

Reflect real-world business or problem concepts when possible (`Invoice`, `Transaction`, `Policy`).
It bridges the gap between technical and business understanding.

---

#### 13. Add Meaningful Context

Place names inside well-named classes, modules, or namespaces.
Don’t overload names with redundant context, but ensure they make sense *within* their scope.
Example: `address` inside `Customer` is enough — `customerAddress` is redundant.

---

### 🪶 Summary Thought

> “The hardest part of choosing good names is developing the descriptive skill and cultural understanding to do it well.”
> Naming isn’t just a syntactic decision — it’s a communication skill that defines how others experience your code.

---

### ⚡ Practical Checklist

✅ Every name should express intent

✅ Avoid misleading or similar-looking names

✅ Use consistent terms for the same concept

✅ Prefer pronounceable, searchable names

✅ Drop unnecessary prefixes and abbreviations

✅ Choose clarity over cleverness

✅ Use context instead of long names

---

### 💬 My Reflection

I realized naming is *not* a small thing — it’s the language of thought for programmers.
Good naming prevents confusion, speeds onboarding, and makes debugging less painful.
It’s less about typing — more about *thinking clearly*.
