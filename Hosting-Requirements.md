# Production setup

See [Running Apps Diagram](https://open-app-builder.com/system/diagrams/) for an overview. 

## Open App Builder API
We provide a Docker image with PostgresDB, [Matomo](#matomo), [Metabase](#metabase), and all other required components to run the API. For instructions on how to install, please see [README](https://github.com/IDEMSInternational/open-app-builder/tree/master/packages/server).


## Authentication
Authentication will need to be set up so users can log in.
### Firebase (Preferred/Current)
A [Firebase](https://firebase.google.com/) project must be set up with both Google and Apple being enabled as [Sign-in methods](https://firebase.google.com/docs/auth). Once this is set up, details of this account will need to be added to GitHub secrets and the `config.env` file as described [here](https://open-app-builder.com/authors/actions/).

### SupaBase (open source on-premises options)
We offer [SupaBase](https://supabase.com/) as an open-source on-premises alternative for authentication. For details of this, along with the Docker image, see [here](https://github.com/IDEMSInternational/open-app-builder-server).


## Analytics (Optional)
### Matomo

Matomo Analytics can be set up on the cloud or on-premises and provides 100% ownership of data. It is open-source. This is why it is the preferred option for analytics, although any other analytics provider may be used. Please refer to the official [Matomo documentation](https://matomo.org/) for how this can be set up. We provide an on-premises set-up packaged within [Open App Builder API](#open-app-builder-api)


## Error Tracking (Optional)
### Glitch Tip 

GlitchTip can be set up on the cloud or on-premises and is open-source. This is why it is the preferred option for error tracking, although other error tracking providers can be used. Please refer to the official [GlitchTip documentation](https://glitchtip.com/) for how this can be set up.


## Data Analytics (Optional)
### Metabase 

Metabase can be set up on the cloud or on-premises and is open-source. This is why it is the preferred option for data analytics, although other data analytics providers can be used. Please refer to the official [Metabase documentation](https://www.metabase.com/) for how this can be set up. We provide an on-premises set-up packaged within [Open App Builder API](#open-app-builder-api).







