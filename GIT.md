# Commit Message Conventions

When making commits to the repository, we follow a set of conventions to maintain consistency and clarity in our commit messages. Each commit message begins with a prefix indicating the type of change being made, followed by a concise description of the change.

## Prefix Definitions

| Prefix          | Definition                                                               |
|-----------------|--------------------------------------------------------------------------|
| **FIX**🐛      | Used for bug fixes.                                                       |
| **PERF**🚀     | Indicates a performance improvement.                                      |
| **UX**🎨       | Denotes a user interface change.                                          |
| **SECURITY**🔒 | Signals a fix for a security problem.                                     |
| **FEAT**✨     | Represents an added feature.                                              |
| **DEV**🛠️      | Reserved for internals changes that don't fit into the above categories.  |

## Example Commit Message

```plaintext
FEAT✨: #11 [Some comment for this commit]
```
In this example, the commit introduces a new feature related to issue #11, with a descriptive comment for this commit. When the commit is related to an issue, always link the issue number before the comment using #.

Adhering to these conventions helps us maintain a clear and organized commit history, making it easier to understand the changes introduced at a glance.
