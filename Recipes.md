Below are some common design patterns and the code to implement them:

###Table of Contents
- [Assign labels](#assign_labels)
- [Choose a neighbor](#choose_neighbor)

-------------------------------------------------

### <a name="assign_labels">Assign labels</a>
In this example, we'll show each player's numeric score privately and assign an alphabetic label that is visible to their neighbors:

###### Recipe
```groovy
// Start with 'A'
def label = 'A'

// Iterate through each player in random order and assign a private score and public label
g.V.shuffle.each { v->
  // The private property, score, keeps track of each player's points
  v.private.score = 1000
  // The public property, score, is displayed, by default, on the player's node
  v.score = label
  // Increment the label (e.g. A->B)
  label++
}
```

### <a name="choose_neighbor">Choose a neighbor</a>
You will often want a player to choose one neighbor (to remove a tie with, contribute points to, etc.) In this example, we're implementing a public goods game where each player can either defect or choose a single neighbor to contribute points to:

###### Recipe
```groovy
// Iterate through each player
g.V.each { v->
  // Create an empty array to hold this player's choices
  def choices = []
  // Define the defect choice
  def defectChoice = [
    name: "Defect (0)",
    result: { 
      v.cooperation = -1
    }
  ]
  // Add the defect choice to the array
  choices << defectChoice

  // Now add one cooperate choice per neighbor
  // we're using public score to identify each neighbor
  // (see 'Assign labels' above)
  v.neighbors.each { n->
    def cooperateChoice = [
      name: "Cooperate with " + n.score + " (-50)",
      result: {
        v.cooperation = 1
        v.private.score -= 50
        n.private.score += 100
      }
    ]
    choices << cooperateChoice
  }

  // Finally, add all choices as an action to the player 
  a.add(v, *choices) 
}
```

