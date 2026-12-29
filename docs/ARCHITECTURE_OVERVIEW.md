# Architecture overview

| Layer | Responsibility |
| --- | --- |
| Next.js | Responsive catalog, navigation, content views and administration |
| Cloudflare Workers | Runs the web application and serves its public interface |
| Supabase Cloud | PostgreSQL-backed academic content, authentication and managed storage |
| Google Drive | Hosts linked documents and enforces their individual sharing settings |
| GitHub | Private version control for the application and a separate public portfolio |

Public pages read published content. The Owner and Content Admins review and publish content through an MFA-protected workflow with different permissions. Document previews use eligible Drive links without copying the files into the web application. These controls allow the public catalog to be useful while keeping private administrative records separate.

Cloudflare Workers Builds connects to the private application repository. The showcase is independently versioned and has no production deployment connection.

[View the architecture diagram](../README.md#architecture-and-publication-flow)
