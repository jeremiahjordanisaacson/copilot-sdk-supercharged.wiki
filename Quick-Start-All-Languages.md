# Quick Start: All 40 Languages

A "Hello, Copilot" example in every supported language. Each example creates a client, opens a session, sends one prompt, and prints the answer. The core SDK examples come from the [Getting Started Guide](https://github.com/jeremiahjordanisaacson/copilot-sdk-supercharged/blob/main/docs/getting-started.md); the others come from each SDK's README, where you will find install steps and more examples.

Before you start:

- Every SDK needs a Copilot runtime that speaks SDK protocol 4 (Copilot CLI 1.0.113 or newer). See [Installation](Installation) for how each SDK finds it.
- The core SDKs (Node.js, Python, Go, .NET) require an explicit client mode. The examples use `coding-agent`; multi-user services should use `empty`.
- The 36 additional SDKs default to `coding-agent` mode and need the Copilot CLI on `PATH`, in `COPILOT_CLI_PATH`, or passed as a CLI path option. Replace `/path/to/copilot` with your CLI location.

## Core SDKs

### Node.js / TypeScript

> Source: `nodejs/README.md`, `docs/getting-started.md`

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient({ mode: "coding-agent" });
const session = await client.createSession({ model: "auto" });

const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content);

await client.stop();
process.exit(0);
```

### Python

> Source: `python/README.md`, `docs/getting-started.md`

```python
import asyncio
from copilot import CopilotClient
from copilot.session import PermissionHandler
from copilot.session_events import AssistantMessageData


async def main():
    client = CopilotClient(mode="coding-agent")
    await client.start()

    session = await client.create_session(
        model="auto", permissions={"on_request": PermissionHandler.approve_all}
    )
    response = await session.send_and_wait("What is 2 + 2?")
    if response and isinstance(response.data, AssistantMessageData):
        print(response.data.content)

    await client.stop()


asyncio.run(main())
```

### Go

> Source: `go/README.md`, `docs/getting-started.md`. Run `go tool bundler` first or set `COPILOT_CLI_PATH`.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	copilot "github.com/microsoft/copilot-sdk/go/v2"
)

func main() {
	ctx := context.Background()
	client := copilot.NewClient(&copilot.ClientOptions{Mode: copilot.ModeCodingAgent})
	if err := client.Start(ctx); err != nil {
		log.Fatal(err)
	}
	defer client.Stop()

	session, err := client.CreateSession(ctx, &copilot.CreateSessionOptions{
		Model: "auto",
	})
	if err != nil {
		log.Fatal(err)
	}

	response, err := session.SendAndWait(ctx, copilot.MessageOptions{
		Prompt: "What is 2 + 2?",
	})
	if err != nil {
		log.Fatal(err)
	}

	if d, ok := response.Data.(*copilot.AssistantMessageData); ok {
		fmt.Println(d.Content)
	}
	os.Exit(0)
}
```

### .NET / C#

> Source: `dotnet/README.md`, `docs/getting-started.md`

```csharp
using Microsoft.Copilot;

await using var client = new CopilotClient(new CopilotClientOptions { Mode = CopilotClientMode.CodingAgent });
await using var session = await client.CreateSessionAsync(new CreateSessionOptions
{
    Model = "auto",
    Permissions = new SessionPermissionOptions
    {
        OnRequest = PermissionHandler.ApproveAll
    }
});
var response = await session.SendAndWaitAsync(new MessageOptions
{
    Prompt = "What is 2 + 2?"
});
Console.WriteLine(response?.Data.Content);
```

## Additional SDKs

### Ada

> Source: `ada/README.md`

```ada
with Ada.Text_IO;            use Ada.Text_IO;
with Ada.Strings.Unbounded;  use Ada.Strings.Unbounded;
with Copilot.Client;         use Copilot.Client;
with Copilot.Session;        use Copilot.Session;
with Copilot.Types;          use Copilot.Types;

procedure Quick_Start is
   Client : Copilot_Client := Create;
   Sess   : Copilot_Session;
   Opts   : Message_Options;
begin
   Start (Client);
   Sess := Create_Session (Client);

   Opts.Prompt := To_Unbounded_String ("What is 2 + 2?");
   declare
      Resp : constant Session_Event := Send_And_Wait (Sess, Opts);
   begin
      Put_Line ("Answer: " & To_String (Resp.Content));
   end;

   Destroy (Sess);
   Stop (Client);
end Quick_Start;
```

### C

> Source: `c/README.md`

```c
#include "copilot/copilot.h"
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    copilot_client_options_t opts = copilot_client_options_default();
    copilot_client_t *client = copilot_client_create(&opts);
    copilot_client_start(client);

    copilot_session_t *session = NULL;
    copilot_client_create_session(client, NULL, &session);

    copilot_message_options_t msg = { .prompt = "What is 2 + 2?" };
    char *response = NULL;
    copilot_error_t err = copilot_session_send_and_wait(session, &msg, 60000, &response);

    if (err == COPILOT_OK && response) {
        printf("Assistant: %s\n", response);
        free(response);
    }

    copilot_session_destroy(session);
    copilot_session_free(session);
    copilot_client_stop(client);
    copilot_client_free(client);
    return 0;
}
```

### C++

> Source: `cpp/README.md`

```cpp
#include <copilot/client.h>
#include <copilot/types.h>
#include <iostream>

int main() {
    copilot::CopilotClient client;
    client.start();

    auto session = client.createSession();

    session->on([](const copilot::SessionEvent& event) {
        if (event.type == "assistant.message") {
            std::cout << event.data.value("content", "") << std::endl;
        }
    });

    auto response = session->sendAndWait({"What is 2 + 2?"});

    session->destroy();
    client.stop();
    return 0;
}
```

### Clojure

> Source: `clojure/README.md`

```clojure
(require '[copilot.client :as client]
         '[copilot.session :as session])

(def my-client (client/create-client :log-level "info"))
(client/start! my-client)

(def sess (client/create-session! my-client :model "gpt-5"))

(def result (session/send-and-wait! sess {:prompt "What is 2 + 2?"}))
(println "Response:" (get-in result [:data :content]))

(session/destroy! sess)
(client/stop! my-client)
```

### COBOL

> Source: `cobol/README.md`

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. HELLO-COPILOT.

       DATA DIVISION.
       WORKING-STORAGE SECTION.
       COPY "COPILOT-TYPES.cpy".
       COPY "COPILOT-VERSION.cpy".

       PROCEDURE DIVISION.
       MAIN-PARA.
      *    Initialize the client (auto-starts the CLI)
           MOVE 1 TO WS-AUTO-START
           CALL "COPILOT-CLIENT-INIT"
               USING WS-CLIENT-OPTIONS WS-RETURN-CODE

      *    Create a session
           MOVE "my-cobol-app" TO WS-SESS-AGENT-NAME
           MOVE "1.0.0" TO WS-SESS-AGENT-VER
           CALL "COPILOT-SESSION" USING WS-SESSION-CONFIG
               WS-SESSION-STATE WS-RETURN-CODE

      *    Send a message
           MOVE "What is 2 + 2?" TO WS-SEND-MESSAGE
           CALL "COPILOT-SESSION" USING WS-SEND-OPTIONS
               WS-SEND-RESULT WS-RETURN-CODE

           DISPLAY "Response: "
               FUNCTION TRIM(WS-RESULT-MESSAGE)

      *    Clean up
           CALL "COPILOT-SESSION" USING WS-SESSION-STATE
               WS-RETURN-CODE
           CALL "COPILOT-CLIENT-STOP" USING WS-RETURN-CODE
           STOP RUN
           .
```

### Crystal

> Source: `crystal/README.md`

```crystal
require "copilot-sdk-supercharged/copilot_sdk"

client = CopilotSDK::CopilotClient.new(
  CopilotSDK::CopilotClientOptions.new(cli_path: "/path/to/copilot")
)
client.start

session = client.create_session(CopilotSDK::SessionConfig.new(model: "gpt-5"))

# send_and_wait returns the assistant's reply text (or nil)
result = session.send_and_wait(CopilotSDK::MessageOptions.new(prompt: "What is 2 + 2?"))
puts result

session.destroy
client.stop
```

### D

> Source: `dlang/README.md`

```d
import copilot;
import std.stdio : writeln;

void main()
{
    auto client = new CopilotClient();
    scope(exit) client.stop();

    auto session = client.createSession();

    session.addEventListener((SessionEvent ev) {
        if (ev.type == SessionEventType.assistantMessage)
        {
            auto content = ev.stringField("content");
            if (!content.isNull)
                writeln("Assistant: ", content.get);
        }
    });

    session.sendAndWait("What is 2 + 2?");
}
```

### Dart

> Source: `dart/README.md`

```dart
import 'package:copilot_sdk_supercharged/copilot_sdk_supercharged.dart';

void main() async {
  final client = CopilotClient(CopilotClientOptions(
    cliPath: '/path/to/copilot',
  ));
  await client.start();

  final session = await client.createSession(SessionConfig(model: 'gpt-5'));

  final response = await session.sendAndWait(
    MessageOptions(prompt: 'What is 2 + 2?'),
  );
  print(response?['data']?['content']);

  await session.destroy();
  await client.stop();
}
```

### Delphi / Object Pascal

> Source: `delphi/README.md`

```pascal
program QuickStart;
{$APPTYPE CONSOLE}
uses
  System.SysUtils, System.JSON,
  Copilot.Client, Copilot.Session, Copilot.Types;

var
  Client: TCopilotClient;
  Session: TCopilotSession;
  Config: TSessionConfig;
  Opts: TMessageOptions;
  Response: TJSONValue;
begin
  Client := TCopilotClient.Create;
  try
    Client.Start;

    Config := Default(TSessionConfig);
    Config.OnPermissionRequest :=
      function(const Req: TPermissionRequest): TPermissionResult
      begin
        Result.Decision := pdApproved;
      end;

    Session := Client.CreateSession(Config);

    Opts := Default(TMessageOptions);
    Opts.Prompt := 'What is 2 + 2?';
    Response := Session.SendAndWait(Opts);
    try
      WriteLn('Final: ', Response.ToJSON);
    finally
      Response.Free;
    end;

    Session.Disconnect;
  finally
    Client.Stop;
    Client.Free;
  end;
end.
```

### Elixir

> Source: `elixir/README.md`. Use v3.1.1 or newer: in earlier 3.x releases the first request to a real Copilot CLI hung.

```elixir
alias Copilot.Client
alias Copilot.Session
alias Copilot.Types.{CopilotClientOptions, SessionConfig, MessageOptions}

{:ok, client} = Client.start_link(%CopilotClientOptions{log_level: "info"})
{:ok, session} = Client.create_session(client, %SessionConfig{})

{:ok, response} = Session.send_and_wait(session, %MessageOptions{prompt: "What is 2 + 2?"})
IO.puts("Response: #{response["data"]["content"]}")

Session.destroy(session)
Client.stop(client)
```

### Erlang

> Source: `erlang/README.md`. Use v3.1.1 or newer: earlier 3.x releases couldn't complete the handshake with a real Copilot CLI. The SDK isn't on Hex; add it to your rebar3 project as described in [Installation](Installation).

```erlang
{ok, Client} = copilot_client:start_link(#{log_level => <<"info">>}),

{ok, Session} = copilot_client:create_session(Client, #{
    model => <<"gpt-5">>
}),

{ok, Response} = copilot_session:send_and_wait(Session, #{
    prompt => <<"What is 2 + 2?">>
}),
io:format("Answer: ~p~n", [Response]),

copilot_session:stop(Session),
copilot_client:stop(Client).
```

### F#

> Source: `fsharp/README.md`

```fsharp
open CopilotSDK.Supercharged.FSharp

async {
    use client = CopilotClient.create CopilotClientOptions.defaults
    do! client.StartAsync()

    let! session = client.CreateSessionAsync(SessionConfig.defaults)

    let! reply = session.SendAndWaitAsync(MessageOptions.create "What is 2 + 2?")
    reply |> Option.iter (fun data -> printfn "Answer: %s" data.Content)

    do! client.StopAsync()
} |> Async.RunSynchronously
```

### Fortran

> Source: `fortran/README.md`

```fortran
program hello_copilot
  use copilot_client_module
  use copilot_types
  use copilot_session_module
  implicit none

  type(copilot_client)         :: client
  type(copilot_client_options) :: opts
  type(copilot_session_type)   :: session
  type(send_options)           :: sopts
  type(send_and_wait_result)   :: result
  integer                      :: ios

  call copilot_client_create(client, opts)
  call copilot_create_session(client, session=session, iostat=ios)

  sopts%message = 'What is 2 + 2?'
  call session%send_and_wait(sopts, result)
  print *, 'Response: ', result%message

  call session%destroy(ios)
  call copilot_stop(client)
end program
```

### Groovy

> Source: `groovy/README.md`

```groovy
import com.github.copilot.*

def client = new CopilotClient()

try {
    def session = client.createSession(model: 'gpt-5')
    def result = session.sendAndWait('What is 2 + 2?')
    println "Answer: ${result?.data?.content}"
    session.destroy()
} finally {
    client.stop()
}
```

### Haskell

> Source: `haskell/README.md`

```haskell
{-# LANGUAGE OverloadedStrings #-}

import Copilot.Client
import Copilot.Session
import Copilot.Types

main :: IO ()
main = do
  client <- newCopilotClient defaultClientOptions
  startClient client

  session <- createSession client defaultSessionConfig

  unsubscribe <- onSessionEvent session $ \evt ->
    case seType evt of
      "assistant.message" -> putStrLn $ "Assistant: " ++ show (seData evt)
      _ -> pure ()

  _ <- sendAndWait session (defaultMessageOptions "What is 2 + 2?") Nothing

  unsubscribe
  destroySession session
  _ <- stopClient client
  pure ()
```

### Java

> Source: `java/README.md`. Java is a fork-owned SDK (package `com.github.copilot`), not the upstream Microsoft Java SDK.

```java
import com.github.copilot.CopilotClient;
import com.github.copilot.CopilotSession;
import com.github.copilot.MessageOptions;
import com.github.copilot.SessionConfig;
import com.github.copilot.Types.PermissionRequestResult;

public class QuickStart {
    public static void main(String[] args) throws Exception {
        // Spawns the `copilot` CLI found on PATH (or COPILOT_CLI_PATH).
        CopilotClient client = new CopilotClient();
        try {
            client.start();

            // Approve every permission request (replace this with your own policy)
            CopilotSession session = client.createSession(new SessionConfig()
                .model("gpt-5")
                .onPermissionRequest((request, sessionId) -> new PermissionRequestResult("approve-once")));

            // Print each assistant message as it arrives
            session.on("assistant.message", event -> System.out.println(event.data.get("content")));

            // Send a message and block until the session is idle (60 second default timeout)
            session.sendAndWait(new MessageOptions("What is 2 + 2?"));
        } finally {
            client.stop(); // also detaches the client's sessions
        }
    }
}
```

### Julia

> Source: `julia/README.md`

```julia
using CopilotSDK

client = CopilotClient(cli_path="/path/to/copilot")
start!(client)

session = create_session(client; model="gpt-5", on_permission_request=approve_all)

on(session) do event
    if event.type == "assistant.message"
        println(get(event.data, "content", ""))
    end
end

send_and_wait(session, "What is 2 + 2?")

disconnect(session)
stop!(client)
```

### Kotlin

> Source: `kotlin/README.md`

```kotlin
import com.github.copilot.*
import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val client = CopilotClient()
    val session = client.createSession()

    val response = session.sendAndWait(MessageOptions(prompt = "What is 2 + 2?"))
    println("Response: ${response?.data}")

    session.destroy()
    client.stop()
}
```

### Lua

> Source: `lua/README.md`

```lua
local CopilotClient = require("copilot.client")

local client = CopilotClient.new({ logLevel = "info" })
local ok, err = client:start()
if not ok then
    error("Failed to start: " .. tostring(err))
end

local session, err = client:create_session()
if not session then
    error("Failed to create session: " .. tostring(err))
end

local response, err = session:send_and_wait({ prompt = "What is 2 + 2?" })
if response then
    print("Answer:", response.data.content)
end

session:destroy()
client:stop()
```

### MATLAB

> Source: `matlab/README.md`

```matlab
client = copilot.CopilotClient();
client.start();

config  = copilot.SessionConfig('Model', 'gpt-5');
session = client.createSession(config);

response = session.sendAndWait( ...
    copilot.MessageOptions('Prompt', 'What is 2 + 2?'));
disp(response.Content);

session.disconnect();
client.stop();
```

### Nim

> Source: `nim/README.md`

```nim
import std/[asyncdispatch, json]
import copilot_sdk

proc main() {.async.} =
  let client = newCopilotClient()
  await client.start()

  let session = await client.createSession(newSessionConfig(
    systemPrompt = "You are a helpful assistant.",
  ))

  let response = await session.sendAndWait(newMessageOptions("What is 2 + 2?"))
  echo response.message

  client.stop()

waitFor main()
```

### Objective-C

> Source: `objc/README.md`

```objc
#import "CPCopilotClient.h"
#import "CPCopilotSession.h"
#import "CPTypes.h"

CPCopilotClientOptions *opts = [CPCopilotClientOptions defaultOptions];
CPCopilotClient *client = [[CPCopilotClient alloc] initWithOptions:opts];

[client startWithCompletion:^(NSError *error) {
    if (error) {
        NSLog(@"Start failed: %@", error);
        return;
    }

    CPSessionConfig *config = [[CPSessionConfig alloc] init];
    [client createSession:config completion:^(CPCopilotSession *session, NSError *error) {
        if (error) {
            NSLog(@"Session error: %@", error);
            return;
        }

        CPMessageOptions *msg = [[CPMessageOptions alloc] init];
        msg.prompt = @"What is 2 + 2?";

        [session sendAndWait:msg timeout:30000 completion:^(NSString *content, NSError *error) {
            NSLog(@"Response: %@", content);
        }];
    }];
}];
```

### OCaml

> Source: `ocaml/README.md`

```ocaml
open Copilot_sdk

let () =
  Lwt_main.run
    (let open Lwt.Syntax in
     let client = Client.create () in
     let* () = Client.start client in

     let* session = Client.create_session client in
     Session.register_permission_handler session Tools.approve_all;

     let msg = Types.make_message "What is 2 + 2?" in
     let* response = Session.send_and_wait session msg in
     (match response with
      | Some ev ->
        let open Yojson.Safe.Util in
        Printf.printf "Answer: %s\n"
          (try ev.data |> member "content" |> to_string with _ -> "")
      | None -> Printf.printf "Timed out\n");

     let* () = Session.destroy session in
     Client.stop client)
```

### Perl

> Source: `perl/README.md`

```perl
use GitHub::Copilot::Client;

my $client = GitHub::Copilot::Client->new();
$client->start();

my $session = $client->create_session();

my $response = $session->send_and_wait({ prompt => 'What is 2 + 2?' });
print "Assistant: " . $response->data->{content} . "\n" if $response;

$session->destroy();
$client->stop();
```

### PHP

> Source: `php/README.md`

```php
<?php

require_once 'vendor/autoload.php';

use GitHub\Copilot\CopilotClient;
use GitHub\Copilot\MessageOptions;
use GitHub\Copilot\SessionConfig;

$client = new CopilotClient();
$client->start();

$session = $client->createSession(new SessionConfig(
    model: 'gpt-5',
));

$response = $session->sendAndWait(new MessageOptions(
    prompt: 'What is 2 + 2?',
));

echo $response?->data['content'] ?? 'No response';

$session->destroy();
$client->stop();
```

### R

> Source: `r/README.md`

```r
library(copilot.sdk.supercharged)

client <- CopilotClient$new()
client$start()

session <- client$create_session(model = "gpt-5")

result <- session$send_and_wait(prompt = "What is 2 + 2?")
cat("Response:", result$data$content, "\n")

session$destroy()
client$stop()
```

### Ruby

> Source: `ruby/README.md`

```ruby
require "copilot"

client = Copilot::CopilotClient.new(cli_path: "/path/to/copilot")
client.start

session = client.create_session(model: "gpt-5")

response = session.send_and_wait(prompt: "What is 2 + 2?")
puts response.data["content"] if response

session.destroy
client.stop
```

### Rust

> Source: `rust/README.md`. Rust is a fork-owned SDK (crate `copilot-sdk-supercharged`, imported as `copilot_sdk`), not the upstream Microsoft Rust SDK. It needs `cli_path`.

```rust
use copilot_sdk::*;

#[tokio::main]
async fn main() -> Result<(), CopilotError> {
    let client = CopilotClient::new(CopilotClientOptions {
        cli_path: Some("/path/to/copilot".to_string()),
        ..Default::default()
    });
    client.start().await?;

    let session = client.create_session(SessionConfig::default()).await?;

    let response = session
        .send_and_wait(
            MessageOptions {
                prompt: "What is 2 + 2?".to_string(),
                ..Default::default()
            },
            None, // default timeout
        )
        .await?;

    if let Some(event) = response {
        if let Some(content) = event.assistant_message_content() {
            println!("Answer: {}", content);
        }
    }

    session.destroy().await?;
    client.stop().await?;
    Ok(())
}
```

### Scala

> Source: `scala/README.md`

```scala
import com.github.copilot.*
import io.circe.*
import scala.concurrent.{Await, ExecutionContext}
import scala.concurrent.duration.*

given ExecutionContext = ExecutionContext.global

val client = CopilotClient()
Await.result(client.start(), 30.seconds)

val session = Await.result(client.createSession(), 30.seconds)

session.on { event =>
  if event.`type` == SessionEventType.AssistantMessage then
    val content = event.data.hcursor.get[String]("content").getOrElse("")
    println(s"Assistant: $content")
}

Await.result(
  session.sendAndWait(MessageOptions(prompt = "What is 2 + 2?")),
  60.seconds
)

Await.result(session.destroy(), 10.seconds)
client.stop()
```

### Shell / Bash

> Source: `shell/README.md`. Needs bash 4+ and `jq`.

```bash
#!/usr/bin/env bash
set -euo pipefail

source /path/to/copilot-sdk-supercharged/shell/lib/copilot_sdk.sh

copilot_client_start
copilot_client_create_session

copilot_session_send_and_wait "What is 2 + 2?"
echo "Response: $COPILOT_SESSION_LAST_RESPONSE"

copilot_session_destroy
copilot_client_stop
```

### Solidity

> Source: `solidity/README.md`. The Solidity SDK is off-chain TypeScript tooling (`CopilotSolidityClient`) built on the Node.js SDK.

```typescript
import { CopilotSolidityClient } from "copilot-sdk-supercharged-solidity";

const client = new CopilotSolidityClient({
    solidityVersion: "0.8.24",
    defaultTestFramework: "hardhat",
});

await client.start();

const report = await client.auditContract(`
    // SPDX-License-Identifier: MIT
    pragma solidity ^0.8.0;

    contract Vault {
        mapping(address => uint256) public balances;

        function withdraw(uint256 amount) external {
            require(balances[msg.sender] >= amount);
            (bool ok, ) = msg.sender.call{value: amount}("");
            require(ok);
            balances[msg.sender] -= amount;
        }
    }
`);

console.log("Findings:", report.findings.length);

await client.stop();
```

### Swift

> Source: `swift/README.md`

```swift
import CopilotSDK

let client = CopilotClient()
let session = try await client.createSession()

let response = try await session.sendAndWait(
    MessageOptions(prompt: "What is 2 + 2?")
)
print(response?.data["content"] as? String ?? "No response")

try await session.destroy()
await client.stop()
```

### Tcl

> Source: `tcl/README.md`

```tcl
#!/usr/bin/env tclsh
lappend auto_path /path/to/copilot-sdk-supercharged/tcl/lib

package require copilot::client

set client [::copilot::client::new]
::copilot::client::start $client

set session [::copilot::client::create_session $client \
    system_prompt "You are a helpful assistant. Be concise."]

set response [::copilot::client::send_and_wait $session \
    [dict create message "What is 2 + 2?"]]
puts "Response: [dict get $response content]"

::copilot::client::stop $client
```

### V (Vlang)

> Source: `vlang/README.md`

```v
import copilot

fn main() {
    mut client := copilot.new_client(copilot.CopilotClientOptions{
        cli_path: '/path/to/copilot'
    })
    client.start() or { panic(err) }
    defer { client.stop() or {} }

    mut session := client.create_session(copilot.SessionConfig{
        model: 'gpt-5'
        on_permission_request: copilot.approve_all
    }) or { panic(err) }
    defer { session.disconnect() or {} }

    response := session.send_and_wait(copilot.SendOptions{
        prompt: 'What is 2 + 2?'
    }, 30_000) or { panic(err) }

    println('Response: ${response}')
}
```

### Visual Basic

> Source: `visualbasic/README.md`

```vb
Imports GitHub.Copilot.SDK

Using client As New CopilotClient()
    Await client.StartAsync()

    Dim session = Await client.CreateSessionAsync(New SessionConfig With {
        .Model = "gpt-5",
        .OnPermissionRequest = PermissionHandlers.ApproveAll()
    })

    Dim done As New TaskCompletionSource(Of Boolean)()

    session.On(Sub(evt)
        If TypeOf evt Is AssistantMessageEvent Then
            Console.WriteLine(DirectCast(evt, AssistantMessageEvent).Data?.Content)
        ElseIf TypeOf evt Is SessionIdleEvent Then
            done.TrySetResult(True)
        End If
    End Sub)

    Await session.SendAsync(New MessageOptions With { .Prompt = "What is 2 + 2?" })
    Await done.Task
End Using
```

### Zig

> Source: `zig/README.md`

```zig
const std = @import("std");
const copilot = @import("copilot-sdk");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    var client = copilot.CopilotClient.init(allocator, .{
        // .cli_path = "/path/to/copilot",
    });
    defer client.deinit();
    try client.start();

    var session = try client.createSession(.{});

    const response = try session.sendAndWait(.{
        .prompt = "What is 2 + 2?",
    }, 30_000);

    if (response) |ev| {
        if (ev.assistantMessageContent()) |content| {
            std.debug.print("Answer: {s}\n", .{content});
        }
    }

    try session.destroy();
    try client.stop();
}
```

## Next steps

- [Installation](Installation) for install commands and runtime setup.
- [SDK Reference](SDK-Reference) for the API surface.
- [Tools and Skills](Tools-and-Skills) to let the agent call your code.
- Each SDK's README in the repo for tools, permissions, hooks, BYOK, and streaming in that language.
