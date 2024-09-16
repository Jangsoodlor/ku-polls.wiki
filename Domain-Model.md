## Iteration 2 Domain Model

![Iteration 2 Model](https://files.catbox.moe/8112p0.png)

Question is the question class. Choice is a class for question.

## Iteration 3 Domain Model
![Iteration 3 Model](https://github.com/user-attachments/assets/4665e981-8837-480c-813f-b6078a76e977)

### Code for votes
```
    @property
    def votes(self):
        """Return the vote of this choice."""
        return self.vote_set.count()
```

self.vote_set is all the votes which have this choice as an attribute. We're using Django's reverse lookup function to get the vote queryset. count() means count the items in the queryset
