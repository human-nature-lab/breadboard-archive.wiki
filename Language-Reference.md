### Graph
In scripts, the graph is represented by the global object, ```g```. The graph is an in-memory [Blueprints TinkerGraph](https://github.com/tinkerpop/blueprints/wiki) and all methods as described in the [JavaDoc](http://www.tinkerpop.com/docs/javadocs/blueprints/2.6.0/) are available. The most commonly used methods and properties of the ```g``` object, including those added by breadboard, are listed below.

-------------------------------------------------

#### Properties

##### g.V

The collection of vertices in the graph

###### Example
```groovy
// iterate through the vertices and assign each a score of 100
g.V.each { v->
  v.score = 100
}
```

-------------------------------------------------

##### g.E

The collection of edges in the graph

-------------------------------------------------

#### Methods

##### g.addVertices(n)

###### Parameters
  - **n**: Number of vertices to add to the graph

-------------------------------------------------

##### g.addAI(a, n, [behavior])

###### Parameters
  - **a**: The PlayerAction object, must be ```a```
  - **n**: Number of AI players to add to the graph with random behavior, by default
  - **behavior**: (optional) A closure that is run when the AI player has a choice to make

###### Example
```groovy
def aiBehavior = { ai->
  // Sanity check to make sure the AI actually has choices to make
  if (ai.getProperty("choices")) {
    def choices = ai.getProperty("choices")
    // Choose a random choice
    def choice = choices[r.nextInt(choices.size())]
    a.choose(choice.uid)
  }
}
// Add 20 AI players using the defined behavior
a.addAI(a, 20, aiBehavior)
```

-------------------------------------------------

### Player Actions
The player actions object is represented by the global object ```a```. The player actions object is used to assign choices to players and record experiment data.

-------------------------------------------------

#### Methods

##### a.add(player, [optional: init], choice, [optional: choice2, choice3, ....])

###### Parameters
  - **player**: The vertex, player, in the graph who is making this choice 
  - **init**: (optional) A closure that is run when this choice or choices are displayed
  - **choice**: A map with the following key/value pairs:
    - name: The label placed on the button 
    - result: A closure that is run when the player clicks this button
    - event: (optional) The event to record in the experiment data if this choice is made, a map with the following key/value pairs:
      - name: A string identifying the event in the data
      - data: A map with one or more key-value pairs
    - class: (optional) A HTML class to apply to the button, allows for styling with CSS

###### Example
```groovy
// Add the choices to cooperate or defect to each player in the graph
g.V.each { v->
  a.add(v, 
    [name: "Cooperate",
		 result: {
		   v.cooperation = 1
			 v.score -= coc * v.neighbors.count()
			 v.neighbors.each { n->
			   n.score += po
			 }
		}],
		[name: "Defect",
		 result: {
		   v.cooperation = -1
		}]
	)
}
```

-------------------------------------------------

##### a.addEvent(eventName, data)
Record an event in the experiment data not associated with a player action.

###### Parameters
  - **eventName**: A string identifying the event in the data
  - **data**: A map with one or more key-value pairs

###### Example
```groovy
// Record the experiment's initial parameters in the data
a.addEvent("GameParameters", 
  ["coc":coc,
	 "po":po,
	 "initScore":initScore,
	 "nRounds":nRounds]
)
```

-------------------------------------------------

### Content
The content object is represented by the global object ```c```. The content object is used to retrieve content entered using the Content dialog for display to clients.

-------------------------------------------------

#### Methods

##### c.get(contentId[, optional: fill_0, fill_1, ...])

###### Parameters
  - **contentId**: A string that matches the name of the tab in the Content dialog
  - **fill_n**: (optional) One or more values with string representations. If provided, each value will replace ```{n}``` in the content where ```n``` is an integer starting from 0 that matches the position of the fill parameter 

###### Example
Given content within a "Tutorial" tab with the following HTML value:

```html
<p>
  Each round you may make the choice to contribute {0} points for 
  each player you are connected with to award them {1} points.
</p>
```

```groovy
// Display tutorial text to each client 
// Fill in the co and po parameters in the content
g.V.each { v->
	v.text = c.get("Tutorial", coc, po)
}
```

If the coc parameter is set to 50 and the po parameter is set to 100 the following text would be displayed:

```
Each round you may make the choice to contribute 50 points for 
each player you are connected with to award them 100 points.
```

-------------------------------------------------
