After listening to Orcasound's live audio streams and recordings, you may become familiar enough with the Salish Sea soundscape to serve as a `moderator` within the Orcasound community. The `moderator` role for orcasite users involves the following opportunities and responsibilities:

**Rewards:**
1. Get notified whenever a human or machine indicates they are hearing something interesting on any of the Orcasound hydrophones. As of 2026, these notifications come as emails, but texts and push notifications are in our roadmap.
2. Issue notifications to the Orcasound live-listening community. As of 2026, this means sending an email to the ~4,000 subscribers who want to listen live to Orcasound's most interesting events (generally biophony, and usually killer whales or humpbacks calling).
3. Help guide and test new features designed for advanced listeners (i.e. alpha-testing moderator UI; opportunities to graduate to the annotator role).
3. A free Orcasound t-shirt (if you don't have one already :) & acknowledgement in the [Hacker Hall of Fame](https://www.orcasound.net/hacker-hall-of-fame/)!

**Responsibilities:**
1. Coordinate your efforts with other moderators. This will likely happen through Zulip first and the Orcasound web app itself soon...
2. Learn how to moderate per the Orcasound standards (see guidance below). And keep learning to be a better listener and moderator.
3. Provide feedback to the orcasite design and development teams to improve the moderator interfaces over time. Initial discussions and questions should happen in the [orcasite channel](https://orcasound.zulipchat.com/#narrow/channel/437031-orcasite) on Zulip; discussed and well-formulated feature requests or bug reports should be made by submitting or adding to an [orcasite issue](https://github.com/orcasound/orcasite/issues/) on Github.
4. Hide any nefarious or offensive comments entered by humans via the free-form text field that allows comments by listeners when they indicate they've heard something interesting in the live stream. These are rare, but important to remove efficiently from the [public reports page](https://live.orcasound.net/reports).

# Registration & promotion

To serve as a moderator, you need to [register for an Orcasound account](https://live.orcasound.net/register) and ask an administrator to promote you from the initial `community scientist` role to the `moderator` role. You can make this request by expressing your interest in the #bioacoustics-analysis channel on Orcasound's Zulip chat platform [here](), or by sending an [email to admin@orcasound.net](mailto:admin@orcasound.net).

# Authentication

To moderate, you must be authenticated to a moderator account. To authenticate, [sign-in here](https://live.orcasound.net/sign-in).

Once authenticated, you're user interface will be a little different from that of an unauthenticated user. For example, a candidate detection page normally only allows a user to play back a recording associated with a report, or temporal group of reports (within 3 minutes of each other). But an authenticated user has 3 additional actions available (highlighted here in red boxes): create a bout, hide/show a comment, and issue a notification.

<img width="800" alt="Screenshot of candidate page with authenticated user actions highlighted in 3 red boxes" src="https://github.com/user-attachments/assets/da179e21-6b20-4c67-9106-31c26850b321" />

See the guidance below for how to take each of these actions responsibly and efficiently...

# Moderation guide

**Note:** This guide generally assumes you are moderating on a laptop of desktop computer with a relatively large screen. Some of these tasks are possible on a smaller screen, like a mobile phone, but bout definition should be done on a larger screen to ensure similar signal detection capabilities between moderators...

## Hide a detection comment

If you notice in the reports stream that a detection has some bad language, misleading content, junk text, or other comments, you can hide it from public view. To do so, go to the reports page, search for the comment, select `View` on the far right. If you are successfully authenticated, the resulting candidate page will include a `Hide` button the the far right. Select it and the comment will still be visible to you and other moderators/admins (as grayed-out text), but will be hidden from the public reports page.

If you make a mistake, you can show the comment again by selecting `Show` in the gray-out row (where the `Hide` link was located)

## Send a live-listening notification

Sending an email to 4,000 subscribers shouldn't be taken lightly. It costs Orcasound a bit of money, but more importantly -- we don't want to annoy our subscribers with notifications that don't result in an inspiring experience of marine wildlife, and thereafter an increase in conservation actions by our listeners. To that end, you should only send a mass email if the following criteria are satisfied:

1. **The live event is really interesting biophony** (sounds made by wildlife), or maybe geophony (sounds of other natural phenomena). Usually this means whales are calling or echolocating. In rare cases it could be a harbor seal vocalizing, sea lions barking, a big storm with lightning strikes, or a swarm of earthquakes. Currently, we don't notify about anthrophony (e.g. sounds from human activities like ship or boat noise, military sonar, pile driving, etc.)
2. **The event is likely just getting started.** This can be hard to judge, but comes with experience and careful consideration of information from sighting networks, when it's available. As an example, calls from J and K pod will likely continue for 30-45 minutes in most behavioral states as the orcas swim past the hydrophone(s) at typical speeds and spatial distributions ("group spread"). If you know from real-time sightings that the pods recently entered the detection range of the hydrophone node and have no reason to believe they will reverse course, then you can be confident the vocal activity will last long enough for most listeners to receive the notification and begin listening live -- ideally for at least half of the event. Sometimes, you're just too late to issue a high-value notification...
3. **The signal-to-noise ratio is high, and is likely to remain high** throughout the event. The main thing that can rapidly alter the SNR for an extended period is an oncoming noisy ship. Use a real-time AIS mapping tool like [Vessel Finder](https://www.vesselfinder.com/) or [Marine Traffic](https://www.marinetraffic.com/) to look "around the corner" for approaching ships that may ruin the live concert! 

If all these conditions are met, select the `NOTIFY SUBSCRIBERS` button (in gray on right side of the screenshot below):

<img width="1464" alt="Screenshot 2024-02-27 at 1 15 54 PM" src="https://github.com/orcasound/orcasite/assets/14044595/4643a6f4-a450-4b48-bf45-08fe4d3b6b0c">

In the resulting modal, add some text that will customize the top header within the email template. For example, type `Southern Resident Killer Whales are currently being heard near the Sunset Bay hydrophones in north Puget Sound (between Edmonds and Mukilteo)!` and you'll get this type of result:

<img width="394" alt="Screenshot 2024-02-27 at 2 10 56 PM" src="https://github.com/orcasound/orcasite/assets/14044595/8a3c3130-9c5a-49bd-ac90-76ba2be60f84">

Next, select the `SUBMIT` button.

If you want to cancel the sending of your notification, select the `CANCEL` button.

If you so desire, watch the progress of your notification sending process. It is throttled to 14 sends/sec to stay below the AWS SES low-cost threshold, so for a list of ~4000 subscribers it will take about 5 minutes.

**Associated resources:**

[Current template]() (Feb 2024)

One mjml editor: ([https://mjml.io/try-it-live](https://mjml.io/try-it-live)) and some other options as well (desktop app, vs code extension).

Another mjml wysiwyg editor: [https://grapesjs.com/demo-mjml.html](https://grapesjs.com/demo-mjml.html)

## Create a bout

While humans and machines listen live together through the Orcasound hydrophone network and its web app, the stream of detections is not yet reliable enough to automatically determine the "most interesting" parts of the soundscape. We call these valuable periods of the continuous acoustic data `bouts` and define them as sequences of signals that occur in a temporal cluster with these two characteristics:

* No audible signals for 3 min before the start of the bout and after the end of the bout
* No visible signals in the default spectrogram (with a ~1-minute viewing window) for 15 min before the start of the bout and after the end of the bout

### Step 1: create a new bout

There are (at least) three ways to begin the bout creation process: from an notification (email), from the `reports` page, or from the `bouts` page. Each method is detailed below.

#### Start from a notification

Simply click on the `Start a new bout` link in the email!

#### Start from the reports page

From the reports page, anyone can follow the `View` link on the far right to listen to a candidate. However, as a moderator you'll also a `+ NEW BOUT` button in the upper right corner. Select it to create a new bout that will include all the detections listed within the candidate bout.

#### Start from the bouts page

The top portion of the [Orcasound bouts page](https://live.orcasound.net/bouts) is meant to show real-time graphs of detection activity across the network. For the live feed from each network node, there is a card with graphs showing the last hour of activity for each detection type: whale, vessel, and other. In the upper right corner of any of the cards is a `+ NEW BOUT` button. Select that button to initialize a new bout. 

In some cases (when different detection types have been reported), you'll need to then select the type of bout: (biophony, geophony, or anthrophony) before proceeding with the moderation process.

### Step 2: Recursively seek the start & end of the bout

Assuming the spectrograms have filled in successfully, zoom in until your view is about 1 minute wide. Select the play button to start listening. Use the time bar at the top with detection numbers to jump around in the detections, marking your first estimates of the start and end time using the `BOUT START` and `BOUT END` links below the spectrogram: 

<img width="800" alt="Moderator bout creation UI" src="https://github.com/user-attachments/assets/51a327b3-ab46-454f-9065-e135f13951d1" />

Before you put too much effort into being sure you've found the final start/end times, hit the `CREATE BOUT` button in the upper right. This will save your work. Now is also a good time to double-check that the type of bout is correct (biophony, geophony, or anthrophony in the drop-down menu just below the spectrogram on the right side.

After creating the bout, the upper right button will change to `UPDATE BOUT` and you should select it intermittently to save your work:

<img width="800" alt="Moderator bout update UI" src="https://github.com/user-attachments/assets/099a1a98-2951-413e-8397-78348a2e5dae" />

Continue using the time bar and `SKIP FORWARD/BACKWARD` buttons to listen and look for signals. Eventually, you should become confident you've found the start and end according to the standard criteria mentioned above. Be sure to listen for the required duration before your current start time and after your current stop time. Then scan visually backwards and forwards looking for signals in the spectrogram. 

You may need to add time on either end to reach the required durations. Do so with the `<< + 15 MINUTES` or `+ 15 MINUTES >>` buttons. (These will often reset your zoom level, so you'll have to zoom back to a window ~1-minute wide...)

Often you'll find a faint signal in the spectogram well beyond the periods where you've listened. To assess it, listen to it! If your ears agree with your eyes that it's a signal, move the bout boundary to include it. Then iterate again on your aural and visual search criteria.

Once you're done, be sure to update the bout. 

### Add a bout title

Add a short descriptive title by clicking on the default one. There are not yet standards on how to title, so be creative... but keep the node location at the end (in parentheses if you prefer). For titling inspiration (and differentiation), you can peruse the lower part of the [bouts page](https://live.orcasound.net/bouts) where past bouts are listed.

### And standard tags

Once you've created a bout, a `TAGS` tab will appear in the lower left corner above the detection list. Try adding some tags by starting to type in the text field and you'll see previous tags appear. If you see that the tag you want to add exists, select it -- 

<img width="300" alt="Screenshot 2026-08-04 at 6 01 38 PM" src="https://github.com/user-attachments/assets/3f567a34-1bd8-4080-8020-912da9be5c95" />

-- if not, finish typing it (use hyphens in lieu of spaces) and select the "Add..." option: 

<img width="300" alt="Screenshot 2026-08-04 at 6 01 50 PM" src="https://github.com/user-attachments/assets/842d6ae4-2ba4-4073-ae79-8faa79676797" />

