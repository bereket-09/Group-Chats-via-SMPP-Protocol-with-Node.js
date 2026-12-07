# SMSphere: group chats over SMS with SMPP and Node.js

**A Node.js backend that turns a short code into an SMS group chat: text the group's number and your message is relayed to every other member through an SMPP connection to an SMSC, with the history kept in MongoDB.**

I built it as a concept to see how far group messaging can go on plain SMS, with no app or data connection on the members' phones.

## What it does

- **Create a group**: give a name and a list of members; the first member becomes the owner and the group gets a random 7-digit short code (starting with `0`). Everyone gets a welcome SMS.
- **Add and remove members** by phone number, with an SMS notice to the group and a welcome SMS to the new member.
- **Relay inbound SMS**: an SMS from a member to the group's short code (SMPP `deliver_sm`) is forwarded to every other member as `From <number>: <message>`. Non-members get a "not a member" reply.
- **SMS commands** sent to the short code: `/list-group-members`, `/show-group-owner`, `/group-info` and `/help`.
- **Broadcast** a message to all members from the API.
- **Chat history**: every relayed message is stored with sender and timestamp, and can be read back per group.
- Ethiopian mobile numbers (`07…`, `7…`, `2517…`, `+2517…`) are validated and normalised to `2517XXXXXXXX`.

## Endpoints

The API listens on port `3000`. A Postman collection is in [`POSTMAN Collections/`](POSTMAN%20Collections/).

| Method | Path | Body / params | Description |
|---|---|---|---|
| `POST` | `/groups/create` | `{ groupName, members: [msisdn, …] }` | Create a group; first member is the owner |
| `POST` | `/groups/users/add` | `{ shortcode, user }` | Add a member |
| `DELETE` | `/groups/users/delete` | `{ shortcode, msisdn }` | Remove a member |
| `POST` | `/groups/send-sms` | `{ shortcode, message, sender }` | Send a message to all members |
| `POST` | `/users/list-groups` | `{ msisdn }` | Groups a number belongs to |
| `GET` | `/groups/list-all-groups` | | All groups |
| `GET` | `/groups/list/:shortcode/members` | | Members of a group |
| `GET` | `/groups/:shortcode/chat-history` | | Message count and chat history |

## Tech stack

Node.js, Express 4, the [`smpp`](https://www.npmjs.com/package/smpp) client (transceiver bind), MongoDB with Mongoose.

## Run it locally

You need Node.js 18+, MongoDB on `127.0.0.1:27017`, and an SMSC or SMPP simulator on `127.0.0.1:2776` that accepts a transceiver bind (for example the open-source SMPPSim or any test SMSC).

```bash
npm install
node index.js      # http://localhost:3000
```

The MongoDB URL (`mongodb://127.0.0.1:27017/group-chat-db`), the SMPP URL and the bind `system_id`/`password` (`test`/`test`, simulator defaults) are set at the top of `index.js`; there are no environment variables. Change them there to point at your own SMSC.

## Project layout

```
index.js               API, SMPP session, inbound message handling and SMS commands
POSTMAN Collections/   Postman collection for the endpoints
TEST FILES/            standalone scripts used to try the SMPP bind and the MongoDB connection
```

## Ideas for later

- Let members leave by SMS (`/leave-group-chat` is listed in `/help` but not implemented yet).
- A separate user profile collection and more commands.

## License

ISC (as declared in `package.json`).
