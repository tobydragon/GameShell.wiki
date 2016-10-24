*Outdated*  

OVerall MVC design

Three top components:
- Domain Model
  - Only hold information about domain, doesn't know other components
- GameView
  - StageView
    -needs a stageModel (built from domain model)
  - needs a controller
- contoller
  - needs a domain model (to build stage models)
  - creates a stageView
  - creates a GameView (passes the StageView)
  - runs a gameLoop function
    - listens for events: checks with views to see what actions to take
- main
  - creates domain model
  - creates a controller and sends the domain model to it
  - starts the game loop by calling the controller function