# Use Cases

- ### UC00 - Drawing a building plan
    
    User is presented with a 2D grid ( where the size of each cell is the same $1\times1\space m^2$)

    User can click either with a mouse/finger/stylus on any square to include it as a part of the building.
    
    Each “active” (meaning that its a part of the floor) square is highlighted with some color 
    
- ### UC01 - Marking key locations on a building plan
    
    Once the user has drawn or imported building plan he can mark key locations
    
    Key locations are places where designer want people to navigate to
    
    Key locations are represented as cells with different color and a name. ( User can modify color and a name of a key location).
    
    User can place multiple instances of the same key location type. ( For example, if designer wants to place multiple restrooms in the building plan, it doesnt make sense for a person to be able to navigate to any restroom in the building, instead he should be able to navigate to the closest one )
    
- ### UC02 - Generate navigation system
    
    This action is only available when user has given a floor plan and placed at least one key location.
    
    Once user presses a button on the website, the request to generate navigation system is sent to the server.
    
    Once server has run an algorithm he sends the design pf navigation system back to the user.
    
    When the response comes back from the server, user will see signs appeared on a building plan (signs will be represented as a cell of some color)
    
    Each sign cell has a list of locations it points to.
    
- ### UC03 -  Export building plan
    
    User will have an option to export building plan as a picture or as a file format which could later be imported back into application to continue working on a building plan
    
- ### UC04 - Import Building plan
    
    User can import building plan in a format which will actually describe its structure, but user cannot import a picture of a building plan.