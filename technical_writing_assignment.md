# Technical Writing Assignment

---

# Part A: User Manual Procedure

## How to Create and Activate a Python Virtual Environment and Install a Package

### Purpose

A **virtual environment** is a private, self-contained folder where Python packages for one project are installed. It keeps each project's packages separate, so installing something for one project cannot break another. This guide shows you how to create a virtual environment, turn it on, and install a package inside it.

### Prerequisites

Before you begin, make sure you have the following:

- A computer running Windows 10 or 11, macOS, or Linux.
- **Python 3.8 or newer** installed. (Download it from python.org. On Windows, tick the box **"Add Python to PATH"** during installation.)
- Access to a **terminal**: Command Prompt or PowerShell on Windows, or Terminal on macOS and Linux.
- An **internet connection**, which is needed to download the package.
- About 10 minutes.

You do not need any previous experience with virtual environments. In this guide, text in `code style` is something you type exactly as shown, then press **Enter**.

> **Note:** Where the commands differ between operating systems, both versions are shown. Use the one for your computer.

### Procedure

**Step 1. Open a terminal.**

- Windows: press the Windows key, type `cmd`, and press Enter.
- macOS: press Command + Space, type `Terminal`, and press Enter.
- Linux: press Ctrl + Alt + T.

*Expected result:* A window opens showing a text prompt, such as `C:\Users\YourName>` or `YourName@computer ~ %`, with a blinking cursor.

**Step 2. Check that Python is installed by typing the command for your system.**

| Windows | macOS / Linux |
|---|---|
| `python --version` | `python3 --version` |

*Expected result:* The terminal prints a version number, for example `Python 3.12.4`. Any version starting with 3.8 or higher is fine.

**Step 3. Create a new folder for your project.**

```
mkdir my_project
```

*Expected result:* The terminal returns to a new prompt with no message. No message means success.

**Step 4. Move into the new folder.**

```
cd my_project
```

*Expected result:* The prompt changes to show the folder name, for example `C:\Users\YourName\my_project>`.

**Step 5. Create the virtual environment.**

| Windows | macOS / Linux |
|---|---|
| `python -m venv venv` | `python3 -m venv venv` |

*Expected result:* The terminal pauses for a few seconds, then returns to a new prompt with no message. A new folder named `venv` has been created.

**Step 6. Confirm that the `venv` folder exists by listing the folder contents.**

| Windows | macOS / Linux |
|---|---|
| `dir` | `ls` |

*Expected result:* The list includes an entry named `venv`.

**Step 7. Activate the virtual environment.**

| Windows (Command Prompt) | Windows (PowerShell) | macOS / Linux |
|---|---|---|
| `venv\Scripts\activate` | `venv\Scripts\Activate.ps1` | `source venv/bin/activate` |

*Expected result:* The command produces no message, but the prompt changes (see Step 8).

**Step 8. Check that the environment is active by looking at the start of your prompt.**

*Expected result:* The prompt now begins with `(venv)`, for example `(venv) C:\Users\YourName\my_project>`.

> **Screenshot 1: Activated environment**
> *What to show:* A screenshot of the terminal window after Step 7. The prompt line should read `(venv) C:\Users\YourName\my_project>` (or the macOS equivalent). Draw a red box around `(venv)` at the start of the line, with a callout label: *"This tells you the virtual environment is active."* Include the line above it showing the `venv\Scripts\activate` command that was just typed, so the reader can see cause and effect.

**Step 9. Install the example package called `requests`.**

```
pip install requests
```

*Expected result:* Several lines of text appear showing the download progress. The last line says `Successfully installed requests-2.32.3` (the version numbers may be different, and other package names may be listed as well).

**Step 10. Confirm the package was installed by listing the installed packages.**

```
pip list
```

*Expected result:* A table appears, and `requests` is one of the rows, with its version number.

> **Screenshot 2: Installed packages**
> *What to show:* A screenshot of the terminal after Step 10 showing the `pip list` table. Highlight the `requests` row in yellow. The `(venv)` prompt must still be visible at the start of the command line, to show that the package was installed inside the virtual environment.

**Step 11. Test that Python can use the package.**

| Windows | macOS / Linux |
|---|---|
| `python -c "import requests; print(requests.__version__)"` | `python3 -c "import requests; print(requests.__version__)"` |

*Expected result:* The terminal prints a version number, such as `2.32.3`, with no error message.

**Step 12. Turn off the virtual environment when you are finished.**

```
deactivate
```

*Expected result:* The `(venv)` label disappears from the start of the prompt. The environment is now off, and the `venv` folder and its packages are still saved on your computer. To use it again, repeat Step 7.

### Troubleshooting: the most common beginner error

**Error message:**

- Windows: `'python' is not recognized as an internal or external command, operable program or batch file.`
- macOS / Linux: `command not found: python`

**What it means:** Your computer cannot find Python. Either Python is not installed, or the terminal does not know where it is.

**How to fix it:**

1. **macOS / Linux:** type `python3` instead of `python` in every command (for example, `python3 -m venv venv`). Newer systems often use the name `python3` only.
2. **Windows:** re-run the Python installer, choose **Modify** or **Repair**, and make sure **"Add Python to PATH"** is ticked. Then **close the terminal and open a new one** (the old window does not pick up the change) and repeat from Step 2.
3. If the error continues, type `py --version` on Windows. If that works, use `py` in place of `python` in the commands.

---

# Part B: API Reference Entry

## Create a Task

Creates a new task inside a project and assigns it to a user.

```
POST /v1/projects/{projectId}/tasks
```

**Base URL:** `https://api.taskflow.example.com`

### Description

Use this endpoint to add a new task to a project. You must provide a title, the ID of the user the task is assigned to, a due date, and a priority level (`low`, `medium` or `high`). You can also add a longer description. When the task is created, it is given a unique ID and the starting status `todo`. By default, the assigned user receives a notification.

The authenticated user must be a member of the project. The person you assign the task to must also be a member of the same project.

### Request Headers

| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | Your access token, in the format `Bearer <access_token>`. |
| `Content-Type` | Yes | Must be `application/json`. |
| `Accept` | No | Set to `application/json`. This is the only format the API returns. |

### Path Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `projectId` | string | Yes | The unique ID of the project the task is added to, for example `prj_4821`. |

### Query Parameters

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `notify` | boolean | No | `true` | If `true`, the assigned user is sent a notification about the new task. Set to `false` to create the task without notifying anyone. |

### Request Body Parameters

The body must be a JSON object.

| Name | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | A short name for the task. Between 1 and 200 characters. |
| `description` | string | No | A longer explanation of the task. Up to 2,000 characters. If left out, the task is saved with an empty description (`null`). |
| `assigneeId` | string | Yes | The ID of the user responsible for the task, for example `usr_1093`. The user must be a member of the project. |
| `dueDate` | string | Yes | The date the task is due, in `YYYY-MM-DD` format (ISO 8601). Must be today or a future date. |
| `priority` | string | Yes | How urgent the task is. Must be exactly one of `low`, `medium` or `high` (lowercase). |

### Example Request

```http
POST /v1/projects/prj_4821/tasks?notify=true HTTP/1.1
Host: api.taskflow.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.example
Content-Type: application/json
Accept: application/json
```

**Request body:**

```json
{
  "title": "Design the login page mockup",
  "description": "Create a mobile and desktop mockup of the new login page, including the password reset link.",
  "assigneeId": "usr_1093",
  "dueDate": "2026-12-15",
  "priority": "high"
}
```

### Example Successful Response

**Status:** `201 Created`

**Response headers (selected):**

```
Content-Type: application/json
Location: /v1/projects/prj_4821/tasks/tsk_90317
```

**Response body:**

```json
{
  "id": "tsk_90317",
  "projectId": "prj_4821",
  "title": "Design the login page mockup",
  "description": "Create a mobile and desktop mockup of the new login page, including the password reset link.",
  "status": "todo",
  "priority": "high",
  "dueDate": "2026-12-15",
  "assignee": {
    "id": "usr_1093",
    "name": "Amina Wanjiru"
  },
  "createdBy": {
    "id": "usr_0452",
    "name": "David Otieno"
  },
  "createdAt": "2026-11-27T12:58:00Z",
  "updatedAt": "2026-11-27T12:58:00Z"
}
```

**Response fields:**

| Field | Type | Description |
|---|---|---|
| `id` | string | The unique ID given to the new task. |
| `projectId` | string | The ID of the project the task belongs to. |
| `title` | string | The task title. |
| `description` | string or null | The task description, or `null` if none was given. |
| `status` | string | The current state of the task. New tasks always start as `todo`. |
| `priority` | string | `low`, `medium` or `high`. |
| `dueDate` | string | The due date in `YYYY-MM-DD` format. |
| `assignee` | object | The user the task is assigned to (`id` and `name`). |
| `createdBy` | object | The authenticated user who created the task (`id` and `name`). |
| `createdAt` | string | When the task was created, in UTC (ISO 8601). |
| `updatedAt` | string | When the task was last changed, in UTC (ISO 8601). Equal to `createdAt` for a new task. |

### Response Codes

| Code | Name | When it occurs |
|---|---|---|
| `201` | Created | The task was created successfully. The new task is returned in the response body. |
| `400` | Bad Request | The request could not be read, for example because the JSON is malformed or a field has the wrong data type (such as a number instead of text). |
| `401` | Unauthorized | The `Authorization` header is missing, or the token is invalid or expired. |
| `403` | Forbidden | The token is valid, but the authenticated user is not a member of the project, or does not have permission to create tasks in it. |
| `404` | Not Found | The project in `projectId` does not exist, or the user in `assigneeId` cannot be found. |
| `415` | Unsupported Media Type | The `Content-Type` header is missing or is not `application/json`. |
| `422` | Unprocessable Entity | The JSON is valid but a value breaks a rule, for example a missing `title`, a title longer than 200 characters, a `priority` other than `low`, `medium` or `high`, a `dueDate` in the past, or an assignee who is not a member of the project. The response lists each problem. |
| `429` | Too Many Requests | You sent too many requests in a short time. Wait for the number of seconds in the `Retry-After` header, then try again. |
| `500` | Internal Server Error | Something went wrong on the server. The problem is not caused by your request. Try again later. |
| `503` | Service Unavailable | The service is temporarily down or under maintenance. Try again later. |

### Example Error Response

**Status:** `422 Unprocessable Entity`

```json
{
  "error": {
    "code": "validation_failed",
    "message": "The request body contains invalid values.",
    "details": [
      {
        "field": "priority",
        "issue": "Must be one of: low, medium, high."
      },
      {
        "field": "dueDate",
        "issue": "Must be today or a future date."
      }
    ]
  }
}
```
