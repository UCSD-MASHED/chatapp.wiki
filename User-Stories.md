## Legend

### Priority (P)

<table>
  <tr>
    <td>1</td>
    <td>Must Have – Main features, fundamental to the basic functionality of the app</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Should Have – Useful features, would significantly increase the efficiency and versatility of the app</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Could Have – Nice-to-have features, not having them will not affect the app</td>
  </tr>
</table>


### Dependencies (D)

The user stories this user story depends on.

### Grouping (G)

<table>
  <tr>
    <td>1</td>
    <td>User</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Messaging</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Friends</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Other</td>
  </tr>
</table>

## User Stories

<table>
  <tr>
    <td>Number</td>
    <td>Story</td>
    <td>P</td>
    <td>D</td>
    <td>G</td>
  </tr>
  <tr>
    <td>US.1</td>
    <td>As a user, I want to be able to login with Google so that I can use the chat app easily.</td>
    <td>1</td>
    <td></td>
    <td>1</td>
  </tr>
  <tr>
    <td>US.2</td>
    <td>As a user, I want to be able to create a user if I logged in for the first time so that other users can find me easily.</td>
    <td>1</td>
    <td></td>
    <td>1</td>
  </tr>
  <tr>
    <td>US.3</td>
    <td>As a user, I want to be able to log out from the application whenever I am done using it.</td>
    <td>1</td>
    <td>US.1, US.2</td>
    <td>1</td>
  </tr>
  <tr>
    <td>US.4</td>
    <td>As a user, I want my session to persist so that I do not have to log in every time I want to use the application.</td>
    <td>1</td>
    <td>US.1,
US.2</td>
    <td>1</td>
  </tr>
  <tr>
    <td>US.5</td>
    <td>As a user, I want to be able to send messages and receive messages from another user.</td>
    <td>1</td>
    <td>US.1, US.2</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.6</td>
    <td>As a user, I want to be able to find other users by typing their username on a search bar so that I can easily find the person I want to chat with.</td>
    <td>1</td>
    <td>US.1, US.2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>US.7</td>
    <td>As a user, I want to be able to see the read receipt so that I know my message is received and read by the other user.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.8</td>
    <td>As a user, I want to be able to see timestamps on each of the messages so that I can track them easily.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.9</td>
    <td>As a user, I want to be able to see simple notifications when I receive a new message.</td>
    <td>2</td>
    <td>US.5</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.10</td>
    <td>As a user, I want to be able to see a list of chats I have participated in so that I can chat with others easily.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.11</td>
    <td>As a user, I want to be able to have a friends list so that I can chat with my friends easily.</td>
    <td>2</td>
    <td>US.1, US.2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>US.12</td>
    <td>As a user, I want to be able to block other users and be able to manage the blocked list so that I don’t get spammed by them.</td>
    <td>2</td>
    <td>US.1, US.2</td>
    <td>3</td>
  </tr>
  <tr>
    <td>US.13</td>
    <td>As a user, I want to be able to start a group message with more than 2 people so that groups can communicate effectively.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.14</td>
    <td>As a user, I want to be able to see other users’ status (online vs offline) so that I know who is reachable.</td>
    <td>2</td>
    <td>US.1, US.2</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.15</td>
    <td>As a user, I want to be able to send emojis so that I can convey my feelings easily.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.16</td>
    <td>As a user, I want to be able to see a typing indicator when other users are typing so that I can wait patiently for 10 more seconds rather than spamming with "?????".</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.17</td>
    <td>As a user, I want to be able to see notifications when other users mentions (@) me in a group chat.</td>
    <td>2</td>
    <td>US.3</td>
    <td>2</td>
  </tr>
  <tr>
    <td>US.18</td>
    <td>As a user, I want to be able to turn on dark mode so that my eyes feel comfortable.</td>
    <td>2</td>
    <td></td>
    <td>4</td>
  </tr>
</table>