# SalonIQ API integration and MCP server: connect SalonIQ to ChatGPT, Claude and any AI agent

**SalonIQ API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your SalonIQ account.** SalonIQ has no official MCP server and no ChatGPT or Claude app; its IQapi is for third party software partners (checked 28 Nov 2026). Cotlet.dev connects your own signed-in SalonIQ account to any AI agent, so you ask in plain words and the AI helps you run the commission report for payroll, list no-shows with a deposit, find duplicate client records, check messages sent and failed, summarise the week and catch appointments with no reminder.

## What you can ask

> Run the commission report for last month, list each team member's commission, technical services included, and flag anyone with unusual totals.

> List this week's no-shows with the deposit paid and who got the credit, and draft the no-show message for each client. Send nothing yet.

> List clients who share an email address or phone number and clients with no mobile number, so I can tidy the database before a campaign.

> Show the SMS and emails sent last week from the system reports, how many failed, and the SMS cost, so I know what the reminders and campaigns cost.

> Give me last week's takings, rebooking rate, retail share and new clients from the Salon Business Summary and the dashboards, compared with the same week last year.

## What owners and managers of salons, barber shops and spas in the UK and Ireland who run the SalonIQ Hub ask their AI to do in SalonIQ

From owners and managers of salons, barber shops and spas in the UK and Ireland who run the SalonIQ Hub' posts on Reddit, forums, review sites and the SalonIQ help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Commission for payroll | "Run the commission report for last month, list each team member's commission, technical services included, and flag anyone with unusual totals." | Monthly |
| No-shows with a deposit paid | "List this week's no-shows with the deposit paid and who got the credit, and draft the no-show message for each client. Send nothing yet." | Weekly |
| Duplicate and incomplete client records | "List clients who share an email address or phone number and clients with no mobile number, so I can tidy the database before a campaign." | When you ask |
| Messages sent and failed | "Show the SMS and emails sent last week from the system reports, how many failed, and the SMS cost, so I know what the reminders and campaigns cost." | Weekly |
| One weekly business summary | "Give me last week's takings, rebooking rate, retail share and new clients from the Salon Business Summary and the dashboards, compared with the same week last year." | Weekly |
| Tomorrow's appointments with no reminder | "List tomorrow's appointments where the client has no mobile number or no reminder scheduled, so I can phone them." | Daily |
| Online deposits to check | "List online bookings from this week with the deposit amount and status, and the ones where the deposit was refunded or never taken." | Weekly |
| Client data export to a sheet | "Export the client data (name, mobile, email, last visit, total spend) to a sheet, so I can use it in another tool or when switching software." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## SalonIQ API

SalonIQ has IQapi for third party software partners, with no public documentation or key for a salon; a client data export to CSV is described in a guide on the Husl help centre (checked 28 Nov 2026). With Cotlet.dev you build your own SalonIQ API: show your AI agent a job once in your signed-in SalonIQ account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/saloniq

Endpoints you can build in a few minutes (none of them exists until you build it):

- `staff-commission`: Commission per team member for a month
- `client-duplicates`: Clients sharing an email address or phone number
- `noshow-deposits`: No-shows with a deposit and who got the credit
- `client-data-export`: Name, mobile, email, last visit and total spend of each client
- `client-messages`: Send a message to a client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/staff-commission`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its SalonIQ tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"saloniq":{"command":"uvx","args":["saloniq-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t saloniq-mcp .
docker run -i --rm -e COTLET_API_KEY saloniq-mcp
```

Tools: `saloniq_guide`, `saloniq_status`, `saloniq_open`, `saloniq_read`, `saloniq_click`, `saloniq_type`, `saloniq_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install saloniq-mcp        # or run it once: uvx saloniq-mcp connect
saloniq-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 saloniq_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 saloniq_agent.py status    # is SalonIQ ready in your Cotlet.dev account
python3 saloniq_agent.py guide     # SalonIQ screens and sign-in link
python3 saloniq_agent.py read      # open SalonIQ, read the page, close the browser
python3 saloniq_agent.py tools     # list Cotlet.dev tools
python3 saloniq_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in SalonIQ

These are real jobs SalonIQ users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in SalonIQ account.

### Reports and payroll

#### Can ChatGPT or Claude run the SalonIQ commission report for payroll and flag unusual totals?

Yes. SalonIQ's Commission report under Reports and Team already works out commission per team member. With Cotlet, ChatGPT or Claude runs it for last month in your signed-in SalonIQ Hub, lists each team member with technical services included and flags unusual totals. Cotlet does not pay anyone.

Ask your agent: "Run the SalonIQ commission report for last month, list each team member's commission, technical services included, and flag anyone with unusual totals."

As an API endpoint: Yes. Do the run once with your agent in Cotlet and save it as an endpoint, then call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT or Claude give me one weekly business summary from SalonIQ, compared with the same week last year?

Yes. SalonIQ has a Salon Business Summary, a Year on Year report and dashboards. With Cotlet, ChatGPT or Claude reads them in your signed-in Hub and writes one short summary of last week's takings, rebooking rate, retail share and new clients against the same week last year.

Ask your agent: "Give me last week's takings, rebooking rate, retail share and new clients from the SalonIQ Business Summary and dashboards, compared with the same week last year."

As an API endpoint: Yes. Save the weekly summary as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email it to you.

### No-shows and deposits

#### Can ChatGPT or Claude list this week's SalonIQ no-shows with the deposit paid and draft the no-show message for each client?

Yes. SalonIQ can process a no-show in the appointment book and send a No Show SMS. With Cotlet, ChatGPT or Claude lists this week's no-shows in your signed-in Hub with the deposit paid and who got the credit, and drafts the message for each client. Nothing is sent until you say yes.

Ask your agent: "List this week's SalonIQ no-shows with the deposit paid and who got the credit, and draft the no-show message for each client. Send nothing yet."

As an API endpoint: Yes. Save the no-show list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude list this week's online bookings in SalonIQ with the deposit status, including refunded or never taken?

Yes. With Cotlet, ChatGPT or Claude reads this week's online bookings in your signed-in SalonIQ Hub and lists each one with the deposit amount and status. It points out the bookings where the deposit was refunded or never taken, so you can follow them up yourself.

Ask your agent: "List SalonIQ online bookings from this week with the deposit amount and status, and the ones where the deposit was refunded or never taken."

As an API endpoint: Yes. Save the deposit check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

### Reminders and messages

#### Can ChatGPT or Claude list tomorrow's SalonIQ appointments with no mobile number or no reminder, so I can phone the clients?

Yes. SalonIQ sends appointment reminders on its own once they are set up under Settings and Reminders. With Cotlet, ChatGPT or Claude reads tomorrow's book in your signed-in Hub and lists the clients with no mobile number or no reminder scheduled, so you can phone them.

Ask your agent: "List tomorrow's SalonIQ appointments where the client has no mobile number or no reminder scheduled, so I can phone them."

As an API endpoint: Yes. Save the daily list as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier.

#### Can ChatGPT or Claude show the SMS and emails SalonIQ sent last week, how many failed and what the SMS cost?

Yes. SalonIQ lists the messages it sends in its system reports. With Cotlet, ChatGPT or Claude opens them in your signed-in Hub for last week, counts the failed ones and adds up the SMS cost, so you see what reminders and campaigns cost.

Ask your agent: "Show the SMS and emails sent last week from the SalonIQ system reports, how many failed, and the SMS cost, so I know what reminders and campaigns cost."

As an API endpoint: Yes. Save the weekly message count as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Clients and data

#### Can ChatGPT or Claude find duplicate and incomplete client records in SalonIQ before I send a campaign?

Yes. With Cotlet, ChatGPT or Claude reads the client reports in your signed-in SalonIQ Hub and lists clients who share an email address or phone number and clients with no mobile number. You tidy the database yourself before the campaign goes out.

Ask your agent: "List SalonIQ clients who share an email address or phone number and clients with no mobile number, so I can tidy the database before a campaign."

As an API endpoint: Yes. Save the duplicate check as an endpoint in Cotlet and call it from n8n, Make, Zapier or a script before each campaign.

#### How do I get my SalonIQ client data into a sheet to use in another tool or when switching software?

Yes. SalonIQ has a Client Data Export to CSV under Reports. With Cotlet, ChatGPT or Claude runs it in your signed-in Hub and puts name, mobile, email, last visit and total spend in a Google Sheet.

Ask your agent: "Export the SalonIQ client data with name, mobile, email, last visit and total spend to a sheet, so I can use it in another tool or when switching software."

As an API endpoint: Yes. Do the export once with your agent in Cotlet and save it as an endpoint, then call it from n8n, Make, Zapier or a script to refresh the sheet.

## Questions from SalonIQ users

**Does SalonIQ have an API?**

SalonIQ has IQapi for third party software partners, with no public documentation or key for a salon; a client data export to CSV is described in a guide on the Husl help centre (checked 28 Nov 2026). With Cotlet.dev you build your own SalonIQ API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/saloniq

**How do I connect SalonIQ to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to SalonIQ once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no SalonIQ API key.

**Is there a way to use Claude with SalonIQ?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own SalonIQ account.

**Is there a SalonIQ MCP server?**

SalonIQ has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own SalonIQ account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does SalonIQ have an API or MCP server I can use for my salon?**

SalonIQ has no official MCP server. Its IQapi is for third party software partners, with no public documentation or keys for a salon (checked 28 Nov 2026). Cotlet.dev works in your SalonIQ Hub in a browser, with no key.

**Can ChatGPT or Claude work inside SalonIQ like its own AI does?**

SalonIQ has its own AI inside the product. Cotlet.dev lets ChatGPT or Claude work in your Hub on the same screens, and also do things outside it, such as put a report in a sheet or draft the message.

## Find it on

- [SalonIQ on Cotlet.dev](https://cotlet.dev/integrations/mcp/saloniq?utm_source=github&utm_medium=readme&utm_campaign=saloniq&utm_content=find)
- [PyPI package saloniq-mcp](https://pypi.org/project/saloniq-mcp/)
- [Odel](https://odel.app/modules/cotlet/saloniq)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/saloniq/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Appointedd MCP](https://github.com/cotlet-connect/appointedd-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/saloniq?utm_source=github&utm_medium=readme&utm_campaign=saloniq

Start free: https://cotlet.dev/signup?app=saloniq&utm_source=github&utm_medium=readme&utm_campaign=saloniq
