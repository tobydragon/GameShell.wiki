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
  - needs a GameView (to update)
