## Top level resources

Contrary of we have been used to, the `cont_id` as for example "yn2015' will no longer be used, but `/YAPCNA/2015`... which reflects the future structure of a 'region authority' and a specific occurrence of that event. They will be internally mapped until such thing will be realised.

* `/api/conferences` - Fetches information about all conferences

* `/api/{name}/{subid}/` - Specific conference 
  * `/api/{name}/{subid}/news/`
    * POST - Post a new news item
    * GET
  * `/api/{name}/{subid}/users/`
    * GET
  * `/api/{name}/{subid}/users/{id}`
    * PUT - Attend the conference
    * DELETE - Delete the participation
  * `/api/{name}/{subid}/talks/`
    * POST - Suggest a talk for the conference
  * `/api/{name}/{subid}/events/`
    * POST - Add a event to the conference
    * GET - Gets the events of the conference
  * `/api/{name}/{subid}/rooms/`
  * `/api/{name}/{subid}/rooms/{id}/schedule`
    * GET - Get the schedule for the specific room

* `/api/news/`

* `/api/news/{id}`

* `/api/users/`

* `/api/users/{id}`
  * GET /api/users?login=sjn

* `/api/users/{id}/schedule`
  * GET - Get the user specific schedule.
  * PUT - Update the users schedule. Must provide a talk_id

* /api/talks/

* /api/talks/{id}
  * PUT - Updates the talk

* /api/talks/{id}/users
  * GET - Get all people attending the talk

* `/api/events`

* `/api/events/{id}`

Every plural resources, like filters and related objects by their path, returns:

    [
      {
        href :  "",
        label : ""
      }
      ...
    ]

Every request for specific resources returns a simple flat JSON object

    {
      attribute1 : "value 1",
      attributew : "value 2",
      ...
    }


For more complex things in a later stage, we'll use content negotiation to provide more complex responds in `application/HAL+json`.


Questions:
Did we come to a decision about versioning?
Whats next?