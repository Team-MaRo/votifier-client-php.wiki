Get the composer package: `composer require d3strukt0r/votifier-client`

And then add this file to the website `index.php`
```php
<?php

require __DIR__ . '/vendor/autoload.php';

use D3strukt0r\VotifierClient\ServerType\ClassicVotifier;
use D3strukt0r\VotifierClient\Vote;
use D3strukt0r\VotifierClient\VoteType\ClassicVote;

if (!is_null($_GET['username'])) {
    $serverType = new ClassicVotifier('127.0.0.1', null, 'MIIBIjANBgkqh...');
    $voteType = new ClassicVote($_GET['username'], 'Testing the Votifier client', $_SERVER['REMOTE_ADDR']);
    $vote = new Vote($voteType, $serverType);

    try {
        $vote->send();
        echo "<p>Connection created, and vote sent. Doesn't mean the server handled it correctly, but the client did.</p>";
    } catch (\Exception $exception) {
        echo "<p>Could not send Vote. Normally this happens when the client can't create a connection.</p>";
    }
}

?>
<!DOCTYPE html>
<html>
    <head>
        <title>Votifier</title>
    </head>
    <body>
        <form>
            <label for="username">Username:</label><br>
            <input type="text" id="username" name="username">
        </form>
    </body>
</html>
```