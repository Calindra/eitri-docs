# Grant access to app stores

For Eitri to publish and maintain your app on **Google Play** and the **App Store**, your team needs to grant some access in your company's developer accounts.

This page lists everything to set up in each store: access for **automated builds**, access for **Eitri team users**, and **additional requirements** for each platform.

=== "Google Play Console"

    ### 1. Automated builds

    - Invite the Service Account below in the Play Console, with access **restricted to the app**:

        ```
        play-store-publisher-6@eitri-play.iam.gserviceaccount.com
        ```

    !!! tip "User is already in too many projects"
        If the invitation fails saying this user is already in too many projects, increase the number before the `@` in the email (e.g. `play-store-publisher-7@eitri-play.iam.gserviceaccount.com`).

    - Grant **only** these permissions:
        - View app information and download bulk reports
        - Release to testing tracks

    ### 2. Eitri team users

    - Invite the users with access **restricted to the app**
    - Grant these permissions:
        - View app information and download bulk reports
        - Manage production
        - Release to testing tracks
        - Manage store presence
        - Manage policy declarations
        - Reply to reviews *(optional)*

    !!! danger "Do not grant"
        Financial data, manage orders, manage users and Admin.

    ### 3. Additional requirements

    - Create the app's initial listing

=== "Apple App Store Connect"

    ### 1. Automated builds

    - Create the key in **Users and Access → Integrations → App Store Connect API → Team Keys**
    - Type: **Team Key** (not Individual Key)
    - Access: **Developer**
    - Check ☑ **Access to Certificates, Identifiers & Profiles**
    - Check ☑ **Access to Cloud Managed App Distribution Certificate**

    !!! info "Send to Eitri — all three items"
        - The `.p8` file (it can only be downloaded once)
        - Key ID
        - Issuer ID

    ### 2. Eitri team users

    - Invite them with the **App Manager** role
    - Uncheck **"Access to all apps"** and select only the Eitri apps

    ### 3. Additional requirements

    - Accept the Apple Developer Program agreements (done by the **Account Holder**)
    - Create the app's initial record

    !!! info "Send to Eitri"
        The developer account's Team ID.
