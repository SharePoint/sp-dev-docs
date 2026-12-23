---
title: Build a contract-file management starter with a coding agent
description: Use SharePoint Embedded and a coding agent to organize two contract matters in a React starter, upload a sample file, and download it in your development tenant.
ms.date: 12/16/2026
ms.topic: how-to
ai-usage: ai-assisted
---

# Build a contract-file management starter with a coding agent

**Applies to:** Developer

<!-- agent:
task_type: how-to
audience: developer
outcome: Organize two contract matters in SharePoint Embedded, upload a fictional note with the MCP server, and download it through a local React app.
next: share-files-manage-permissions.md
-->

Build a React starter that a legal team can use to organize contract files. A *matter* is a collection of documents for one contract, such as a master services agreement or a nondisclosure agreement (NDA). In this walkthrough, you'll create two matters, upload a note to one of them with a coding agent, and download that same note through the app. The starter doesn't implement legal review, approvals, electronic signatures, or renewal tracking.

## What runs in your development tenant

The React starter runs on your computer. SharePoint Embedded stores the files in your Microsoft 365 development tenant. The *owning app* is the Microsoft Entra application registered to manage this starter's storage. Its [*container type*](../plan/container-types-containers.md) groups the containers that belong to the app and defines settings they share, such as which applications can access them.

Unlike a simulation, this walkthrough creates real containers, one for each matter and a default container. Use the resource IDs returned by provisioning. Data and IDs from a demo don't carry over.

> [!CAUTION]
> Use a development tenant and fictional files. The prompts create resources and can grant another user access. Check the tenant and review each proposed change before approving it.

## Why use the MCP server?

You can build the same app [without the MCP server](build-app-end-to-end.md). In this walkthrough, the [SharePoint Embedded Model Context Protocol (MCP) server](sharepoint-embedded-mcp-server.md) gives the coding agent tools to provision the owning app and storage, generate the React starter, and write its configuration from the saved resource IDs. Without those tools, you or the agent must implement those steps and pass the identifiers between them. The server doesn't implement the file browsing and download experience for you.

## Prerequisites

- Visual Studio Code with GitHub Copilot in agent mode. Other supported clients have their own [installation instructions](sharepoint-embedded-mcp-server.md#install-and-configure).
- A Node.js version supported by the installed MCP package. Check the [server prerequisites](https://github.com/microsoft/SharePoint-Embedded-MCP-Server#prerequisites).
- The [Azure CLI](/cli/azure/install-azure-cli) and a Microsoft 365 development tenant with SharePoint. If you don't have the [required administrative access](sharepoint-embedded-mcp-server.md#prerequisites), ask the tenant administrator to review the owning-app registration and permission consent with you. Access to a matter's files doesn't grant permission to provision resources.
- An available trial container-type slot. A tenant can have one free trial type at a time. It lasts 30 days and allows five containers, including recycled containers. This example uses three: the default container and two matters. An expired trial still occupies its slot until removed. If a trial already exists, [resume your own example](#resume-an-interrupted-build) or use another development tenant. Don't remove someone else's trial or enable paid billing to continue. See [Create a trial container type](create-container-type.md#create-a-trial-container-type).

Install the preview MCP server in your client. Record the client and installed server versions so you can reproduce the result. The tutorial starts from the [React reference app](https://github.com/microsoft/SharePoint-Embedded-MCP-Server/tree/main/samples/react-spa-functions); the build prompt asks the agent to extend its root file list with folder navigation and download.

[!INCLUDE [Install the SharePoint Embedded MCP server](../includes/mcp-install-buttons.md)]

## Understand the app's storage model

| In the starter | In SharePoint Embedded | Tool the agent uses |
|---|---|---|
| App setup | The owning Microsoft Entra app, its [container type](../plan/container-types-containers.md), and a default container | `project_provision` |
| One contract matter | One container: the content and permission boundary for that matter | `container_create` |
| Drafts, signed copies, and correspondence | Three folders in the matter's container | `content_folder_create` |
| Contract notes | A text file in the matter's Drafts folder | `content_file_upload` |
| A reviewer | A [container member](share-files-manage-permissions.md#understand-container-roles) with a role such as writer | `container_permissions_manage` |

SharePoint Embedded stores the files and enforces access. If your app needs a due date or a contract stage, you can [define columns on a container and set field values on its files](container-metadata.md). Your app still implements the workflow that acts on those values.

## Build the app

The React starter is a single-page application (SPA). It uses the Microsoft Authentication Library (MSAL) to sign you in and request access to Microsoft Graph on your behalf.

Open an empty local folder in Visual Studio Code. For a new build, don't point the agent at an existing app. If you use more than one tenant, first [isolate this server's state](#check-the-servers-tenant).

1. Replace `<tenant-id>` with the development tenant ID and sign in:

   ```powershell
   az login --tenant <tenant-id> --allow-no-subscriptions
   az account show --query tenantId --output tsv
   ```

1. Open Copilot Chat in agent mode and paste this prompt:

   ```text
   Build a contract-file starter in the empty folder I opened. Use the SharePoint
   Embedded MCP server, trial billing only, and fictional data. Don't deploy.

   1. Run status_get. Show the tenant ID and ask me to confirm it before making
      changes. Stop on a mismatch. For this example, use the name "Contract Matters"
      for the owning app. Only reuse an app if I confirm its ID and ownership.
      Complete owning-app sign-in and list all container types. If a trial exists,
      show its ID and owning app and stop. Don't remove it or enable paid billing.
   2. Use project_provision with the confirmed owning app to create the
      "Contract Matters" trial type and its default container. Record their IDs.
   3. Use project_scaffold with architecture react-spa-functions and project
      name contract-matters in the empty target folder. Use project_hydrate_config
      before creating either matter. Don't overwrite an existing project.
   4. Set up a distinct local SPA callback path, such as /auth/callback.html.
      Configure MSAL and the callback page for the app's sign-in flow. Register
      that exact URI under Single-page application. Preserve the desktop
      loopback redirect and existing unrelated redirects.
   5. Use container_create, not the app UI, for "Fabrikam master services agreement"
      and "Northwind mutual NDA". Request content-access consent first, then
      create Drafts, Signed, and Correspondence in each matter. Record their IDs.
   6. Extend the reference app: open folders, return to the matter root, refresh
      the current folder, and provide a keyboard-accessible Download action.
      Read the selected file from Microsoft Graph as the signed-in user.
      Surface request errors. Don't use public sharing links, mock file contents,
      or client secrets in browser code.
   7. Show me the changes. Run the production build and start the app locally.
      Return the local URL and the tenant, owning-app, type, and container IDs.
      Report any incomplete steps; a running server isn't proof of tenant access.
   ```

1. Review the tool calls and permission requests. Azure CLI sign-in, owning-app sign-in, and browser sign-in to the generated app are separate. File and folder operations also require explicit content-access consent.
1. Open the returned local URL and sign in. In **Connection details**, compare the tenant, owning app, and container type IDs with the provisioning output. Select **Refresh**: you should see the default container, **Fabrikam master services agreement**, and **Northwind mutual NDA**.
1. Open each matter. Check that you can open **Drafts**, **Signed**, and **Correspondence** and return to the matter root. Keep the IDs for a retry or cleanup.

If any check fails, see [Troubleshooting setup](#troubleshooting-setup).

## Upload and download your first file

1. In the same chat, paste:

   ```text
   Confirm the saved tenant and Fabrikam master services agreement container ID.
   Locate its existing Drafts folder. If Fabrikam-MSA-notes.txt already exists,
   ask me before replacing it. Don't create a new container or folder.
   Use content_file_upload to upload Fabrikam-MSA-notes.txt into Drafts with
   this exact text: Review the renewal terms.
   Report the result and the container, folder, and file IDs.
   ```

1. Approve content access if requested. In the app, open **Fabrikam master services agreement** > **Drafts**, then refresh the folder.
1. Select **Download** for **Fabrikam-MSA-notes.txt**. Open the downloaded file in a text editor. Its contents should be `Review the renewal terms.`
1. Reload the app, sign in again if required, and return to the same folder. Confirm the file is still listed.

An upload response or a file name in a list doesn't prove that a user can retrieve the contents. If you can't open **Drafts** or there's no **Download** action, ask the agent to finish the app changes before counting the workflow as complete.

For the APIs behind these actions, see [List the children of a drive item](/graph/api/driveitem-list-children) and [Download a file, including from a JavaScript app](/graph/api/driveitem-get-content).

## Add a reviewer (optional)

Use an approved test account. Replace `<reviewer-email>` in the prompt:

```text
Show me the saved tenant, the Fabrikam master services agreement container ID,
and the proposed role for <reviewer-email>. After I approve the change, use
container_permissions_manage to add the account as a writer on that container
only. Don't change permissions on any other matter.
```

Have the reviewer sign in with their own account, open the existing note in **Drafts**, and download it. Assigning a role and confirming effective access are separate checks. If access fails, check app consent and [container membership](share-files-manage-permissions.md#understand-container-roles) rather than granting an administrator role.

## Clean up

Stop the local server. That doesn't remove tenant resources or local files. When you no longer need the example, use the same MCP server instance: `project_cleanup` acts on its saved state, not the display name you type. It doesn't purge containers.

> [!WARNING]
> Permanent deletion can't be undone. Check the tenant, resource IDs, and contents before approving deletion. Stop if resources are shared with another app or subject to retention.

```text
1. Verify the saved tenant, owning-app ID, and Contract Matters trial type ID.
   List all active and recycled containers of that type. Match only the default
   container and the two example matters by saved ID. Stop on any mismatch.
2. Show their names and IDs. Ask before soft-deleting the approved containers.
   Ask separately before permanently removing each one from the deleted
   collection. If the installed tool doesn't support recycled-container deletion,
   stop and report it. Don't retry an active-container operation.
3. Use container_list and container_deleted_list to verify both collections
   are empty. Allow for propagation and repeat reads, not irreversible deletes.
4. Preview project_cleanup without confirmation. Show the trial type and app
   it will remove. Only after I approve, run with confirm=true. Keep protection
   for billed resources enabled. Report any incomplete deletion.
```

## Troubleshooting setup

### Resume an interrupted build

Don't paste the new-build prompt into a partially completed project. Use the saved IDs, not display names, to resume:

```text
Run status_get. Compare the tenant, owning app, trial type, and container IDs
with my earlier run. Inspect my existing project, configuration, and folders.
Show what succeeded, what's missing, and your resume plan. Wait for approval.
Reuse only confirmed resources. Don't scaffold over files, reset state,
delete resources, or enable paid billing. Stop if ownership is uncertain.
Repeat browser sign-in, folder navigation, and the sample download afterward.
```

### Check the server's tenant

Set separate absolute `SPE_DATA_DIR` and `AZURE_CONFIG_DIR` paths for each tenant's MCP server instance. Before signing in, set `AZURE_CONFIG_DIR` in the terminal to the same path configured for that server. Restart that instance and compare the tenant reported by `status_get` with your intended tenant. A successful sign-in in another terminal doesn't switch a running server. Don't clear another instance's cache. See [MCP server configuration](sharepoint-embedded-mcp-server.md#configuration).

### Check the browser callback

For `AADSTS9002326` or `AADSTS50011`, compare the exact URI requested by MSAL with the app registration. Microsoft Entra ID [ignores localhost port numbers when matching redirects](/entra/identity-platform/reply-url#localhost-exceptions). Use distinct paths: for example, `http://localhost` for the MCP **Mobile and desktop applications** redirect and `http://localhost:5173/auth/callback.html` for the **Single-page application** redirect. Use the app's actual port. Configure the app to serve that callback page and use it in MSAL; changing the registration alone isn't enough.

### Check trial capacity and content access

- **Trial quota (HTTP 422):** Use `container_type_list` and `container_type_get` to identify the existing trial and its owning app. Inspect both active and recycled containers. An expiry date doesn't mean it's safe to delete data. If the trial belongs to someone else, contact its owner or use another development tenant.
- **Content access denied:** Review the separate `content_access_grant` request for the intended instance. It lets the server use content tools; it doesn't grant the signed-in user access to a matter. See [Troubleshoot content-tool consent](https://github.com/microsoft/SharePoint-Embedded-MCP-Server/blob/main/docs/TROUBLESHOOTING.md#content-tools-fail-before-content_access_grant).

### Use the supported cleanup workflow

If the service reports `Admin operations are not permitted on this container.`, stop the administrative deletion attempt. Use the owning application's supported workflow or contact its owner. Application-only access requires the `FileStorageContainer.Selected` application permission, the appropriate container-type grant, and a valid credential. Don't add administrator roles, bypass retention, or export private keys to force cleanup.

Don't create credentials without the owner's approval. If the owner authorizes a temporary credential, preserve existing credentials and remove only the temporary credential and its private key afterward.

[Deleting an active container](/graph/api/filestorage-delete-containers) and [permanently removing a recycled container](/graph/api/filestorage-delete-deletedcontainers) are different operations. For `Operation not supported` or `Invalid hostname for this tenancy`, record the server version, error, and correlation ID. Don't repeat a failed destructive call. If your installed tool doesn't support the required operation, get approval for a supported method or contact Microsoft support. Don't delete the owning app first.

## Next steps

- [Search across containers and files](search-containers-files.md).
- [Define metadata columns and store values on files](container-metadata.md).
- [Share files and manage container permissions](share-files-manage-permissions.md).
