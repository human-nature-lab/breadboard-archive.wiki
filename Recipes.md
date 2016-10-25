Below are some common design patterns that come up when programming experiments using breadboard and the code to implement them:

###Table of Contents
- [Assign labels](#assign_labels)
- [Choose a neighbor](#choose_neighbor)

-------------------------------------------------

### <a name="assign_labels">Assign labels</a>
In this example, we'll show each players' numeric score privately and assign an alphabetic label that is visible to their neighbors:

###### Recipe
```groovy
// Start with 'A'
def label = 'A'

// Iterate through each player and assign private score and public labels
g.V.shuffle.each { v->
  // The private property, score, keeps track of each players' points
  v.private.score = 1000
  // The public property, score, is displayed, by default, on the player's node
  v.score = label
  // Increment the label
  label++
}
```

### <a name="choose_neighbor">Choose a neighbor</a>
You will often want a player to choose one neighbor to perform an action on, for instance, removing a tie or contributing points. In this example it's a public goods game where each player can either defect or choose a single neighbor to contribute points to:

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
      // No change in points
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
      	v.private.score -= 50
      	n.private.score += 100
			}
    ]
    choices << cooperateChoice
	}

	// Finally, add an action to the player with each of the choices we created above:
  a.add(v, *choices) 
}
```

