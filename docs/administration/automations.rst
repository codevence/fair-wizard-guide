Automations
***********

An automation runs one or more actions when an event occurs or a schedule is due. Conditions let us decide which events should run the actions. A login automation runs during sign-in and can control access and assignments.

Where to find Automations
=========================

Open :guilabel:`Administration` → :guilabel:`Automations` to manage organization automations. With multiple workspaces, open :guilabel:`Settings` → :guilabel:`Automations` in a workspace to manage automations for that workspace. The available options depend on our permissions and where we create the automation.

Create an automation
====================

#. Choose :guilabel:`Create` and enter a name. The new automation starts disabled.
#. In :guilabel:`Editor`, choose what starts the automation. An event runs it after an action in FAIR Wizard. A schedule runs it at the configured times.
#. Add conditions if only some events should run the automation. For example, check the exact name of a saved project version.
#. Add the actions to run. Depending on the trigger and our permissions, we can send email, update project tags or access, send a webhook, or run Python.
#. Save the configuration. Enable the automation when it is ready to run.

The :guilabel:`YAML` tab shows the same definition as text and provides a :guilabel:`Definition Reference`. Use the reference to see which events, fields and actions are available.

.. TODO::

   Add the 5.1 Automations list and Editor screenshots after capture.

Project events
==============

* **Projects:** create, clone, import, migrate to a new knowledge model version, or delete a project.
* **Settings and access:** change project settings, including tags and sharing, or add, remove, or change a user's or group's project access.
* **Versions and files:** create a named project version, or upload or delete a project file.
* **Documents:** request generation, delete a document, or complete or fail a submission.

The event catalogue in the Definition Reference also covers knowledge models, document templates, users, workspaces and Analytics, depending on the automation's scope.

Check a run
===========

Use :guilabel:`Runs` to see what triggered the automation, whether the conditions were met, and which actions succeeded, failed or were skipped.

Use :guilabel:`Run with test event` to try the configuration with sample data. Test runs skip built-in actions such as email and tag changes. Webhooks and scripts run, so check the destination and code before testing.

Example: tell project owners that a review is complete
======================================================

Create an automation with the event ``project.versionCreated``. Add a condition that checks whether ``data.version.name`` equals ``Reviewed``. Add a send-email action with the project owners as recipients. When the reviewer saves a named version called **Reviewed**, the automation emails the owners with a link to the project.

Creating a named version is a separate step from changing the questionnaire phase. Answer edits, comments and phase changes do not have their own automation triggers in 5.1. See :ref:`questionnaire-version-history` for naming a version.

.. _login-automations:

Login automations
=================

A login automation can use OpenID or SAML identity information to decide whether a user may sign in and to assign profile details, roles, workspace membership and user groups. Manage it through the configured identity provider with :guilabel:`Manage Automations` and the required settings permissions.

#. Open the saved OpenID or SAML provider in :doc:`authentication settings </settings/authentication/index>`.
#. In its :guilabel:`Automation` section, choose :guilabel:`Create automation` or :guilabel:`View automation`.
#. In :guilabel:`Editor`, review the sign-in trigger and edit the code. Enable the automation when it is ready and save your changes.
#. Test sign-in with a dedicated account. Open :guilabel:`Runs` to inspect the request, response and log output.

Assignments
-----------

An authorized response includes a required ``workspaces`` array. Each entry identifies one workspace, an optional workspace role and the user groups to add there. An optional ``tenantRoleUuid`` assigns the organization role.
The assignment part of a response has this structure (the UUIDs below are illustrative):

.. code-block:: json

   {
     "tenantRoleUuid": null,
     "workspaces": [
       {
         "workspaceUuid": "11111111-1111-4111-8111-111111111111",
         "roleUuid": null,
         "userGroupUuids": []
       }
     ]
   }

Use the complete response contract and event model in the `Integration SDK documentation <https://integration-sdk.fair-wizard.com/en/develop/>`_; this fragment shows the assignment fields, not the complete login response.
An empty array is valid when no membership should be added. A single-workspace instance still uses the array form.

How access is updated
---------------------

Assignments apply on every relevant login. Listed workspace and group memberships are added; memberships omitted from the response remain.
A role value replaces the corresponding role. A missing or null role leaves an existing assignment unchanged, or uses the default for a new user/member.
Groups must belong to the workspace under which they are listed. Duplicate workspace entries or invalid role/group/workspace references make the login fail; validation completes before assignment changes are written.

.. warning::

   An automation can overwrite an organization role on login, including an administrator's role. Test with a dedicated account and keep a working administrative sign-in method before changing the automation.
