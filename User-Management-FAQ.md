## Resolving an eCHIS-KE Logic Error
This error happens when vital information is missing on the Community Health Unit. You'll need to add the information onto the CHU to resolve this. 
https://www.loom.com/share/80e130733d094e4a829bdfe063d8b1e6

## Deleting an empty CHU or CHP Area
This is useful for removing duplicates but only works when the place you want to delete has no data in it. So you can't delete a CHU with CHP areas like this; or a CHP area with households.  The "trick" is that you need to delete the "contact" within the area, and then you can delete the empty area.

https://github.com/medic/cht-user-management/assets/9014751/4c22af31-5307-41d4-bdfc-bbfdbfda1951

## How to Reset an Existing CHP's password
Follow these steps to [Reset an Existing Password](https://www.loom.com/share/1fb1e126d0254210aea3da5a210e81d9?sid=7e21bc9c-a763-4bff-8e01-6f73631442c6).

## Error fetching tasks or Error fetching targets 
`Error fetching tasks` or `Error fetching targets` can look like either of these:
![image](https://github.com/user-attachments/assets/d69b2f53-9a96-46f0-8442-80378018521d)
![image](https://github.com/user-attachments/assets/003d1070-0d88-4507-a1ee-812d348c2e90)

This error can happen for a variety of reasons, but the most frequently cause is that the user's account was not properly created. Typically, accounts in this state were created without the User Management Tool.

Recommended steps to resolve the issue:

1. Login to the User Management Tool for your instance
1. Follow the steps to `Replace a CHP`, replacing the CHP with a new CHP with the exact same name and phone number
1. Login using the CHP's new credentials

If this does not resolve the issue, please escalate on the User Management Support WhatsApp channel. Please share the instance and the username.

## Change User Language
[Change User Language.webm](https://github.com/user-attachments/assets/eb7c3524-93d7-4f2b-9cf7-1506ab55ca04)

## For a better app experience

If a user sees this error

![image](https://github.com/user-attachments/assets/e0b0ffd5-7a7b-4d54-9436-5674ad941efd)

> For a better app experience, please contact your administrator or supervisor. Let them know to update cht-android.

Confirm the following:

1. Confirm you are not using the eCHIS training app. This error is visible to all users on the training app.
1. Upgrade to the latest [Android System Webview](https://play.google.com/store/apps/details?id=com.google.android.webview)
1. Upgrade to the latest [eCHIS Kenya App](https://play.google.com/store/apps/details?id=org.medicmobile.webapp.mobile.moh_kenya_echis)

# Managing the Contact Hierarchy 
## Moving a CHP or CHU

1. Log in to the user management tool via https://users.echis.go.ke/
2. Click on the Manage tab, then select Move CHP or CHU.
3. Provide the required details as per the form layout and click the move button
<img width="1434" height="902" alt="move CHP" src="https://github.com/user-attachments/assets/3bd92655-3899-4c5c-bc01-f14f3e24a5c1" />
4. A summary of the CHP details to be moved is generated as shown below. This enables the user manager to verify them for correctness.
<img width="1418" height="690" alt="summary" src="https://github.com/user-attachments/assets/1f110d92-826a-4af8-84db-fbb0dbb310ec" />
5. Lastly, click the CONFIRM MOVE button. The CHP or CHU will be moved accordingly

**NB:** _**Please ensure all affected users have synced their data fully before they are moved, or data may be lost**_.

## Renaming a CHU
Select the CHU and then click "Edit"

https://github.com/medic/cht-user-management/assets/9014751/c26e7d71-0324-47b7-bb45-c470d6c773a2

## Data in eCHIS is not showing in the User Management Tool
Please click "Refresh". This pulls the latest info in eCHIS into the User Management Tool.

![image](https://github.com/medic/cht-user-management/assets/9014751/6902f9e6-d2ab-49a2-8cdb-c905ab7ba0ac)

You can also refresh the data directly on the input form. This is helpful in cases where you've created places on eCHIS, eg. CHUs, and want them to be immediately available on the user management app without leaving the form to click `refresh` as shown above.

![refresh](https://github.com/user-attachments/assets/f5724a62-f58e-4c2b-a74b-e9c81fdfa351)

![Screenshot 2025-06-20 at 19-01-35 CHT User Management Tool](https://github.com/user-attachments/assets/f141880d-a235-42c5-8ec5-319389e45c20)

![Screenshot 2025-06-20 at 19-02-08 CHT User Management Tool](https://github.com/user-attachments/assets/02007d98-41a1-4cac-a438-299af3b1c663)

After the refresh is done, the search results will be updated with the place you created


## How can a CHA correct a CHP name or phone number
You should use these steps only to correct spelling mistakes or edit phone numbers. If you want to change the CHP who is managing the area, you should [Replace an Existing Community Health Promoter](https://www.loom.com/share/0dc7881611664d7b8cbd6c810f95035b) so fresh credentials are issued and the old credentials are deactivated.

[CHA changing CHP Name and Phone Number.webm](https://github.com/medic/cht-user-management/assets/9014751/b501172b-e49d-4ae3-b0c8-2303a5ae4e70)

## Merging Duplicate CHPs or CHUs
https://www.loom.com/share/ff30ef54144845f2bdef082eb5fcec26?sid=eadc04f2-5852-4d47-90c2-fce004ecf5cb

## Deleting a CHP Area
https://www.loom.com/share/2796f2fbf3d4410ca5c99b39723dd882?sid=7b77635a-3f1d-4c54-b4a9-38128dfd2933

## Missing places in search suggestions 
User managers can be assigned new places in the CHT if they need to see suggestions from these new places in the UMT forms

![Screenshot 2025-01-21 at 16-35-15 App Management](https://github.com/user-attachments/assets/0eae166a-f815-4a37-8f58-addd0542abd9)

# Audit log

## Admin users

An audit log exists which is used to keep track of who created a user and when. This is only accessible by admin users but can be exposed via other tools eg. [couch2pg](https://github.com/medic/cht-couch2pg/) for dashboards. The Audit log is stored on the contact documents themselves in CouchDB. For example, this is a stanza on the JSON from a contact created with the tool:

```json
  "user_attribution": {
    "tool": "cht_usr-1.0.2",
    "username": "medic",
    "created_time": 1706062507968
  }
```

For replacements, the previous primary contact is logged

```json
"user_attribution": {
    "tool": "cht-user-management-2.1.18",
    "username": "medic",
    "created_time": 1750851793126,
    "replacement": "New Chp Area",
    "warnings": [],
    "previousPrimaryContacts": [
      "c8ff5f0cbaf6f6419139d154830088b3"
    ]
  }
```

Some none-blocking unresolved warnings at the time of creation are logged

```json
"user_attribution": {
    "tool": "cht-user-management-2.1.18",
    "username": "medic",
    "created_time": 1750851555359,
    "warnings": [
      "A place with the same \"CHU Code\" exists on the instance. ID \"[\"b541d403-6c11-4f80-a1a0-27f35670ca3b\"]\""
    ]
  }
```

To get a list you would need to download every single contact document and aggregate the data you're looking for. Alternately, you may be able to get this data with a [couch2pg instance](https://github.com/medic/cht-couch2pg/).
