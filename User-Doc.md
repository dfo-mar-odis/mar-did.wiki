# User Guide

## About mar-did

mar-did is a dashboard for managing marine mission records, datasets, and files. It helps users track mission information, submit and review data files, update dataset status, and keep operational comments.

## Sign in

The application currently uses Django's built-in authentication.

- Open the application's login page and sign in with your account.
- You must be signed in to perform actions that require authentication.
- Some actions may require maintainer or administrator permissions.

Azure OAuth2 is a possible future enhancement; it is not the current sign-in method.

## Key concepts

### Mission

A mission represents a cruise or field data collection effort. A mission can include a name, descriptor, platform, program, organizations, and legs with dates and other details.

### Dataset

A dataset is a collection of data associated with a mission. A dataset can have a data type, status, files, comments, and subscribers.

### File intake

File intake is the process of submitting files to a dataset. The application checks whether a file already exists in the dataset. If there is a conflict, the existing file may need to be archived before the replacement can be submitted.

### Archive

Archiving marks a file as no longer active while retaining its record. Use archival when a file is superseded and should remain available for reference.

## Common tasks

### Find a mission

Use the mission list to browse and filter missions. The available filters include mission name, descriptor, and year.

### Review a dataset

Open the dataset associated with the mission to review its status, files, comments, and other available information.

### Submit files

1. Open the relevant dataset.
2. Select the files to submit.
3. Review any validation messages.
4. If the application reports that a file already exists, follow the archive workflow before submitting the replacement.

### Update a dataset's status

Use the dataset status control to update the status as work progresses. Status names configured in the application include states such as `EXPECTED`, `LAB`, `SUBMITTED`, `RECEIVED`, and `COMPLETE`; the statuses available to you depend on the application's configuration.

### Archive files

Use the dataset's archive controls to mark superseded files as archived. If you are replacing a file, archive the existing version before submitting the new one when prompted.

### Download files

Select the files you need and use the download action. Selected files are provided as a ZIP download.

### Add comments

Add comments to a mission or dataset to record operational notes, decisions, or follow-up information.

## Typical workflow

1. Sign in.
2. Find the relevant mission.
3. Open the associated dataset.
4. Review the dataset status and current files.
5. Submit new files or archive superseded files as needed.
6. Update the dataset status as work progresses.
7. Add comments to record relevant context.
8. Download files when needed.

## Permissions

Some actions are restricted by role or group membership. If you cannot access a page or complete an action:

- confirm that you are signed in
- check with your maintainer that your account has the required access
- contact an administrator if the action requires elevated permissions

## Troubleshooting

### A file cannot be submitted

- Check whether a file with the same name already exists in the dataset.
- If the application asks you to archive the existing file, archive it before submitting the replacement.
- If the issue continues, contact a maintainer.

### A page or action is unavailable

- Sign in again and retry.
- Check whether your account has the required permissions.
- Ask a maintainer or administrator to confirm your access.

### A file type or data type appears incorrect

Contact a maintainer. File type and intake path mappings are configured by the application and may need to be updated.

## Good practices

- Use clear, consistent file names.
- Archive superseded files rather than replacing them without retaining the prior version.
- Add comments when a status change or file replacement needs explanation.
- Confirm that you are working in the correct mission and dataset before submitting or archiving files.

## Getting help

For everyday tasks, use this guide. For installation, configuration, database setup, or deployment, see the [Developer Guide](DEVELOPER_GUIDE.md).