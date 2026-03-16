# How-to guides for Orcasite administration

Orcasite is deployed (as of late 2018) via the Heroku Git (use heroku CLI = command line interface). Each Heroku app (for live, beta, and dev.orcasound.net) has a distinct Postgres database and host URL.

The databases have an evolving number of tables. As of September 2023 they include:

1. **feeds** - one live feed for each hydrophone location
2. **detections** - a new detection is created when a human listener indicates they hear something interesting
3. **candidates** - a new candidate is defined when a new detection occurs more than 3 min after a previous candidate’s last detection
4. **users** - users are initially network admins and moderators, but may have other roles (e.g. hydrophone host organization)
5. **subscribers** - are entities who would like to subscribe to some type of notification
6. **subscriptions** - options for subscribers include emails upon 2 types of events: new human detection, and/or candidate confirmed by a moderator
7. **notifications** - communication events with subscribers via subscriptions

## How-to: play in the "Graphical" playground!

As of `orcasite` UI version 3, a GraphiQL playground has been implemented at [live.orcasound.net/graphiql](https://live.orcasound.net/graphiql). (Thanks, Skander!) Below are a couple screenshots of the playground and current data schemes, as well as some sample queries.

** The playground in v3 **

<img width="983" alt="Screenshot 2023-12-01 at 3 53 23 PM" src="https://github.com/orcasound/orcasite/assets/14044595/594aee8a-315d-4020-b5b6-34a1ceeeab48">

** Example data Schema view **

![graphiql-schema](https://github.com/orcasound/orcasite/assets/14044595/8df57699-2096-4b04-90fb-0a4993532492)

Here are some handy links for learning more, and then some example queries:

* [GraphiQL on Github](https://github.com/graphql/graphiql) (pronounced "Graphical", i.e. /ˈɡrafək(ə)l/ )
* [GraphiQL tutorial](https://docs.sciencelogic.com/latest/Content/Web_Content_Dev_and_Integration/GraphQL_API/graphiql_browser.htm) by ScienceLogic

### Example GraphiQL queries

#### View production feeds

```
query {
  feeds {
    name
    slug
    location_point
  }
}
```

#### Count current candidates

```
query {
  candidates {
    count
  }
}
```
Returns `3989` on 12/1/2023; `4373` on 2/10/24.

#### Count current detections

```
query {
  detections {
    count
  }
}
```
Returns `7062` on 12/1/2023; `7655` on 2/10/24.

#### Show 5 most-recent detections in the WHALE category

```
{
  detections (limit: 5, filter: {category: {eq: WHALE}} ) {
    results {
      timestamp
      description
      feed {
        slug
      }
    }
  } 
}
```

Returns this on 2/10/24 at 00:30 Pacific:

<img width="586" alt="Screenshot 2024-02-10 at 12 30 57 AM" src="https://github.com/orcasound/orcasite/assets/14044595/e1097d3b-aafa-4641-9eef-4fa52049cd98">

#### Seek a datetime range of feed segments

From Skander to Adrian in [Zulip post on 1/14/2025](https://orcasound.zulipchat.com/#narrow/channel/437030-general/topic/Orcasound.20Summit.202025/near/493696678):

Here's an example of a query you can run to retrieve the audio data segments available for a particular hydrophone location (identified by its `feed slug` value) between a start datetime and an end datetime (specified within the GMT time zone).

```
{
  feedSegments(
    filter: {
      startTime: { greaterThanOrEqual: "2024-12-03T23:46:38.760957Z" }
      endTime: { lessThanOrEqual: "2024-12-03T23:56:38.760957Z" }
      feed: { slug: { eq: "orcasound-lab" } }
    }
    sort: { field: START_TIME, order: DESC }
    limit: 5
  ) {
    results {
      startTime
      endTime
      duration
      bucket
      bucketRegion
      cloudfrontUrl
      fileName
      playlistM3u8Path
      playlistPath
      playlistTimestamp
      segmentPath
      feedId
    }
  }
}
```

Timestamps are in UTC, and the feed slugs can be found with their own query:

```
{
  feeds {
    id
    slug
  }
}
```


### Use your queries elsewhere

After testing your queries in the playground, you may want to access information from Orcasound's databases programmatically (e.g. using CuRL or [pyCurl](http://pycurl.io/)), or in another app like [Postman.com](https://web.postman.co/) . It may be helpful to peruse the Orcasound API documentation: [Swagger](https://live.orcasound.net/api/json/swaggerui) | [Redoc](https://live.orcasound.net/api/json/redoc) 

Here's syntax that worked for the Orcasound's API (as of 11/1/2024) in a Postman POST:

POST `https://live.orcasound.net/graphql`

And a `curl` query

`curl -s https://live.orcasound.net/api/json/feeds`

As a (related aside): here's syntax that worked for the [OrcaHello API](https://aifororcasdetections.azurewebsites.net/swagger/index.html) (as of 11/1/2024) in a Postman and `curl` GET query:

GET `https://aifororcasdetections.azurewebsites.net/api/detections`

`curl -X GET https://aifororcasdetections.azurewebsites.net/api/detections` 

## How-to: create a bout for any date-time & location

As of early 2026, non-authenticated users can construct a URL to view spectrograms pre-generated for a suite of detections listed via the new [reports page that aggregates human and machine detections](https://live.orcasound.net/reports). Here is an example of the URL formatting which could be adjusted by changing a node name and date-time stamp to be centered on a detection or candidate -- 

`https://live.orcasound.net/bouts/new/orcasound-lab?time=2026-01-21T22:26:00Z`

If there are no detections at the xyzt, 

## How-to: add a node (in a live network)

### Overview

Each hydrophone location is a node in the physical network. Within a deployed version of orcasite, the node represented by a row in the `feeds` table. That table is part of this Postgres database schema (as of 2022):

<img width="299" alt="Orcasite-Postgres-scheme" src="https://user-images.githubusercontent.com/14044595/167025844-7e39304f-775c-4904-b455-572e18f9e12a.png">

For example, the `feeds` table as of 5/5/2022 (with three hydrophone locations in Washington State) looks like this:

<img width="1119" alt="Orcasite-Postgres-feed-dump" src="https://user-images.githubusercontent.com/14044595/167026164-2025e8f4-16db-47b6-b0aa-ef4b227e8a4e.png">

Here's a description of the 7 fields in the `feeds` table:

1. `id` = a unique index associated with this row in the table
2. `name` = A human readable description of the location. In v2 this text string is used to populate the drop-down feed list.
3. `node_name` = a string with format `device_location_name` that uniquely identifies the location within the S3 buckets used to store audio data from this location. Note that `rpi` stands for Raspberry Pi, the device type currently running at each Orcasound location. Sometimes node_name is also used to organize other content for the node, like text and images in the `orcasite` S3 bucket used within each feed page of the v2 UI.
4. `slug` = a string used at the end of `live.orcasound.net` or `beta.orcasound.net` to complete the URL of a given feed page, e.g. `https://live.orcasound.net/orcasound-lab`
5. `inserted_at` = a timestamp when the row was created
6. `updated_at` = a timestamp when the row was updated most recently
7. `location_point` = the latitude and longitude of the node location, encoded in [Well Known Binary](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry) format

So, as an example, to add a new node at Sunset Bay (between Mukilteo and Edmonds in Puget Sound), you will need the following fields and values:

* `name` = Sunset Bay
* `node_name` = rpi_sunset_bay
* `slug` = sunset-bay
* `location_point` = 010100000073f757355f955ec09b50246fb7ee4740 (based entering the Well Known Text = WKT `POINT(-122.33393605795372 47.86497296593844)` into this [handy WKB-point converter site](https://rodic.fr/blog/online-conversion-between-geometric-formats/)

### Current feed table values
***Last update 8/13/24 live nodes*** (via the ["View production feeds" Graphiql query executed at live.orcasound.net/graphiql](https://github.com/orcasound/orcasite/wiki/Administration-guide#example-graphiql-queries))

```
{
  "data": {
    "feeds": [
      {
        "location_point": {
          "coordinates": [
            -123.058779,
            48.591294
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "North San Juan Channel",
        "slug": "north-sjc"
      },
      {
        "location_point": {
          "coordinates": [
            -122.6040035,
            48.0336664
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "Bush Point",
        "slug": "bush-point"
      },
      {
        "location_point": {
          "coordinates": [
            -122.33393605795372,
            47.86497296593844
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "Beach Camp at Sunset Bay",
        "slug": "sunset-bay"
      },
      {
        "location_point": {
          "coordinates": [
            -123.1735774,
            48.5583362
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "Orcasound Lab",
        "slug": "orcasound-lab"
      },
      {
        "location_point": {
          "coordinates": [
            -122.760614,
            48.135743
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "Port Townsend",
        "slug": "port-townsend"
      }
    ]
  }
}
```

***Last update 8/13/24 for beta nodes*** (via the ["View production feeds" Graphiql query executed at beta.orcasound.net/graphiql](https://github.com/orcasound/orcasite/wiki/Administration-guide#example-graphiql-queries))

```
 "data": {
    "feeds": [
      {
        "location_point": {
          "coordinates": [
            -122.37267,
            47.388383
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "Point Robinson",
        "slug": "point-robinson"
      },
      {
        "location_point": {
          "coordinates": [
            -122.32512,
            47.34922
          ],
          "crs": {
            "properties": {
              "name": "EPSG:4326"
            },
            "type": "name"
          },
          "type": "Point"
        },
        "name": "MaST Center Aquarium",
        "slug": "mast-center"
      }
    ]
  }
}
```


### Adding a new feed manually

Currently (May 2022), the only way to add a new feed is by manually connecting to the running app. First, you need to have installed the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli). After logging in with the CLI, you can connect to the Elixir interactive shell (IEx) by running:

```
heroku run POOL_SIZE=2 iex -S mix -a orcasite
```

In this case we're connecting directly to the production app (orcasite) but we could easily connect to another app (e.g. orcasite-beta):

```
heroku run POOL_SIZE=2 iex -S mix -a orcasite-beta
```

Once IEx is up and running you should see something like this

<img width="560" alt="image" src="https://user-images.githubusercontent.com/1069628/168954420-1adf7547-c2b7-497d-9baa-96e0a149e5e7.png">

From here, we'll use [Ecto](https://hexdocs.pm/ecto/Ecto.html) to directly make changes to the database (be careful!). Entering the following will create a new entry in the database for the Sunset Bay hydrophone.

```elixir
alias Orcasite.Repo
alias Orcasite.Radio.Feed

feed = %Feed{
  location_point: Geo.WKT.decode!("SRID=4326;POINT(-122.33393605795372 47.86497296593844)"),
  name: "Sunset Bay",
  node_name: "rpi_sunset_bay",
  slug: "sunset-bay"
}
Repo.insert!(feed)
```

We're done! The new feed should show up in the database and on the site. Don't forget to update S3 bucket with the HTML content and images, and of course, make sure the node is streaming to the `streaming-orcasound-net` bucket.

## How-to: send an email to subscribers (as of 2023, post-MailChimp)

1. Review [reports from Orcasound listeners](https://live.orcasound.net/reports) (while authenticated and approved as a moderator)
2. Listen to the candidate event until you are 100% sure the listener heard a whale.
3. Select the NOTIFY SUBSCRIBERS button (in gray on right side of the screenshot below), if all these conditions are met:

    3a. the signal to noise ratio is currently good enough for an exciting and compelling live-listening session;

    3b. you believe that the acoustic event is likely to continue for at least 5-10 more minutes (e.g. the signals are not rapidly fading out); and,

    3c. you expect noise levels to not increase rapidly during the event (e.g. you've checked for approaching vessels via <a href="https://vesseltraffic.com">vesseltraffic.com</a>

<img width="1464" alt="Screenshot 2024-02-27 at 1 15 54 PM" src="https://github.com/orcasound/orcasite/assets/14044595/4643a6f4-a450-4b48-bf45-08fe4d3b6b0c">

4. In the modal, add some text that will customize the top header within the email template. For example, type `Southern Resident Killer Whales are currently being heard near the Sunset Bay hydrophones in north Puget Sound (between Edmonds and Mukilteo)!` and you'll get this type of result:

<img width="394" alt="Screenshot 2024-02-27 at 2 10 56 PM" src="https://github.com/orcasound/orcasite/assets/14044595/8a3c3130-9c5a-49bd-ac90-76ba2be60f84">

5. Select the `SUBMIT` button.
6. If you want to cancel the sending of your notification, select the `CANCEL` button.
7. If you so desire, watch the progress of your notification sending process. It is throttled to 14 sends/s to stay below AWS SES low-cost threshold, so for a list of ~4000 subscribers it will take about 5 minutes.

**Associated resources:**

[Current template](https://live.orcasound.net/reports/cand_02vob8r29dofbrF316sCfg) (Feb 2024)

One mjml editor: ([https://mjml.io/try-it-live](https://mjml.io/try-it-live)) and some other options as well (desktop app, vs code extension).

Another mjml wysiwyg editor: [https://grapesjs.com/demo-mjml.html](https://grapesjs.com/demo-mjml.html)