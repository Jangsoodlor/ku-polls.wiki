## Iteration 2 Domain Model

![Iteration 2 Model](https://files.catbox.moe/8112p0.png)

Question is the question class. Choice is a class for question.

## Iteration 3 Domain Model
![Iteration 3 Model](https://github.com/user-attachments/assets/4665e981-8837-480c-813f-b6078a76e977)

```
def votes(choice:Choice, username:Str) -> int:
    """Return the total number of votes for a choice."""
    vote = Vote.objects.get(choice=choice)
    if username not in vote.voters:
        vote.count += 1
        vote.voters.append(username)
```
    
