*↑ Parent: [[More]]*

*← Previous: [[Migrate from MagiCircles1 to MagiCircles2]]*

1. Make sure you read the entire documentation for [[MagiModel]], [[Models recommendations]] and [[MagiModel utils]] to make sure you're aware of all the features.

2. Create the model in `${PROJECT}/models.py`.

3. Go through each fields in the old model and ask yourself:

    - Does it still make sense to have this field? Can we remove it?
    - Is there a different, smarter way we can store this data?
    - Is there anything in the MagiModel documentation that I could follow to improve this field?

4. Make sure you check all the boxes in the **checklist** at the end of [[MagiModel]].

Try your best to follow everything MagiCircles offers, but don't worry about getting anything wrong or forgetting anything. The other developers will take the time to review everything and help, so it's totally fine!

# → Next: [[Production Environment]]