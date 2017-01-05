# Package Diagram

![](https://github.com/CollaBoardTeam/collaboard-diagrams/blob/master/Package/Package%20Diagram.jpg)

## Relevant Notes

* Socket - Sockets implementation, which allows to create the real-time collaboration.
* Server - Instance of express server.
* RoutesAuth - Decide whether or not the route has authentication.
* RouterSetup - Setup all the routes.
* RoutesController - Controls routes' logic.
* Wrapper - Wrap all access to the db via repository.
* DAL - Data Access Layer.