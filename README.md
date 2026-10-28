# Research Collaboration & Expert Recommendation System

A desktop app for research scholars at PES University: search papers, find faculty
whose research matches a topic, and run research projects with collaborators,
from the first request to a published paper.

Built for UE23CS352B (Object Oriented Analysis & Design), January to April 2026,
by a team of four. The brief and the course guidelines are the two PDFs in this
folder.

## What it does

- **Paper search** by keyword, domain and status, with filters stacked at runtime
  (Decorator).
- **Expert recommendation**: scores each of the 175 seeded faculty profiles
  against the query and returns the best matches (Strategy, behind a Facade).
- **Collaboration requests**: send, accept or decline. A request is refused if
  the person is already on the project or a request is already pending.
- **Project workspace**: team chat, progress updates and public feedback. When a
  project is completed, a paper is published with every member as an author.
- **Notifications**: collaboration requests and decisions raise in-app
  notifications. Publishing a paper fires an Observer event, with an email
  observer that sends the alert through an n8n webhook.
- **Roles**: researcher, reviewer, admin and visitor, created through a factory;
  passwords are hashed with BCrypt.

## Stack

Java 17, Spring Boot 3.2 (Spring Data JPA, Spring Security, Spring Mail),
MySQL 8, JavaFX 21, Maven, and n8n with Google Gemini for the workflows.

## Repository layout

| Path | Contents |
|---|---|
| `research-collab/` | The application: Maven project, source, n8n email workflow. Its README has the full design write-up (patterns, SOLID, team split). |
| `n8n-setup-main/` | Docker Compose setup for running n8n locally behind ngrok. |
| `prototype - 1/` | First n8n prototypes: the faculty scraper, the Gemini search agent and the scraped data. |
| `Untitled Diagram.drawio.png` | Class diagram. |

The code is layered as MVC: JavaFX views call controllers, controllers call
Spring services, and services use JPA repositories. Each view and controller
names the team member who owned that use case in its header comment.

## Running it

You need Java 17+, Maven 3.8+, MySQL 8 running locally, and optionally n8n for
email notifications.

```bash
export DB_USERNAME=root
export DB_PASSWORD=<your MySQL password>
export MAIL_USERNAME=<gmail address>           # optional
export MAIL_PASSWORD=<gmail app password>      # optional
export N8N_WEBHOOK_URL=https://<your-ngrok-domain>/webhook/research-update   # optional

cd research-collab
mvn clean install
mvn javafx:run
```

The database `research_collab` is created on first start, and the faculty data in
`research-collab/src/main/resources/data/experts.csv` is loaded into it. n8n is
only needed for the email workflow.

## Current limitations

- The recommendation screen offers three strategies, but only keyword matching is
  implemented. The "AI-Powered" and "Hybrid" strategies currently fall back to
  keyword matching; the Gemini search agent runs as a separate n8n chat workflow.
- `spring.jpa.hibernate.ddl-auto=create` rebuilds the schema on every start, so
  data does not persist between runs.
- Collaboration notifications are only logged to the console so far.
- No email observers are registered yet, so publishing a paper does not send any
  emails until subscribers are attached to `PaperPublicationSubject`.
- There are no automated tests yet.
