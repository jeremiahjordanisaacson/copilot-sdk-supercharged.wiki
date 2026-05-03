# Quick Start: All 40 Languages

A "Hello, Copilot" example in every supported language. Each example creates a client, starts a session, sends a message, and prints the response.

## Node.js / TypeScript

> Source: `nodejs/src/client.ts`

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({ model: "gpt-5" });
const reply = await session.sendAndWait("What is 2+2?");
console.log(reply.data.content);
session.destroy();
await client.stop();
```

## Python

> Source: `python/copilot/client.py`

```python
import asyncio
from copilot import CopilotClient

async def main():
    async with CopilotClient() as client:
        async with await client.create_session(model="gpt-5") as session:
            result = await session.send_and_wait("What is 2+2?")
            print(result.data["content"])

asyncio.run(main())
```

## Go

> Source: `go/client.go`

```go
package main

import (
    "fmt"
    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    client, _ := copilot.NewClient(copilot.ClientOptions{})
    defer client.Stop()
    session, _ := client.CreateSession(copilot.SessionConfig{Model: "gpt-5"})
    defer session.Disconnect()
    result, _ := session.SendAndWait("What is 2+2?")
    fmt.Println(result.Data)
}
```

## .NET / C#

> Source: `dotnet/src/CopilotClient.cs`

```csharp
using var client = new CopilotClient(new() { CliPath = cliPath });
await client.StartAsync();
var session = await client.CreateSessionAsync(new() { Model = "gpt-5" });
var result = await session.SendAndWaitAsync("What is 2+2?");
Console.WriteLine(result.Data.Content);
await session.DestroyAsync();
await client.StopAsync();
```

## Java

> Source: `java/src/main/java/com/github/copilot/CopilotClient.java`

```java
CopilotClient client = new CopilotClient(new CopilotClientOptions().cliPath(cliPath));
CopilotSession session = client.createSession(new SessionConfig());
Types.SessionEvent reply = session.sendAndWait(new MessageOptions("What is 2+2?"));
System.out.println(reply.data.get("content"));
session.destroy();
client.stop();
```

## Rust

> Source: `rust/src/client.rs`

```rust
use copilot_sdk::CopilotClient;

#[tokio::main]
async fn main() {
    let client = CopilotClient::new(Default::default()).await.unwrap();
    let session = client.create_session(Default::default()).await.unwrap();
    let reply = session.send_and_wait("What is 2+2?").await.unwrap();
    println!("{}", reply.content().unwrap_or_default());
    session.disconnect().await.unwrap();
    client.stop().await.unwrap();
}
```

## Ruby

> Source: `ruby/lib/copilot/client.rb`

```ruby
require 'copilot'

client = Copilot::Client.new(cli_path: cli_path)
session = client.create_session
reply = session.send_and_wait("What is 2+2?")
puts reply.data["content"]
session.destroy
client.stop
```

## PHP

> Source: `php/src/CopilotClient.php`

```php
$client = new CopilotClient(['cliPath' => $cliPath]);
$session = $client->createSession();
$reply = $session->sendAndWait("What is 2+2?");
echo $reply->data['content'];
$session->destroy();
$client->stop();
```

## Kotlin

> Source: `kotlin/src/main/kotlin/com/github/copilot/CopilotClient.kt`

```kotlin
val client = CopilotClient(CopilotClientOptions(cliPath = cliPath))
val session = client.createSession(SessionConfig())
val reply = session.sendAndWait(MessageOptions("What is 2+2?"))
println(reply.data?.get("content"))
session.destroy()
client.stop()
```

## Dart

> Source: `dart/lib/src/client.dart`

```dart
final client = CopilotClient(cliPath: cliPath);
await client.start();
final session = await client.createSession(SessionConfig());
final reply = await session.sendAndWait('What is 2+2?');
print(reply.data['content']);
await session.destroy();
await client.stop();
```

## Swift

> Source: `swift/Sources/CopilotSDK/CopilotClient.swift`

```swift
let client = CopilotClient(cliPath: cliPath)
try await client.start()
let session = try await client.createSession(SessionConfig())
let reply = try await session.sendAndWait("What is 2+2?")
print(reply.data["content"] as? String ?? "")
try await session.destroy()
try await client.stop()
```

## Scala

> Source: `scala/src/main/scala/com/github/copilot/CopilotClient.scala`

```scala
val client = CopilotClient(CopilotClientOptions(cliPath = cliPath))
val session = client.createSession(SessionConfig())
val reply = session.sendAndWait("What is 2+2?")
println(reply.data("content"))
session.destroy()
client.stop()
```

## Elixir

> Source: `elixir/lib/copilot/client.ex`

```elixir
{:ok, client} = Copilot.Client.start_link(cli_path: cli_path)
{:ok, session} = Copilot.Client.create_session(client)
{:ok, reply} = Copilot.Session.send_and_wait(session, "What is 2+2?")
IO.puts(reply.data["content"])
Copilot.Session.destroy(session)
Copilot.Client.stop(client)
```

## Lua

> Source: `lua/copilot/client.lua`

```lua
local copilot = require("copilot")
local client = copilot.Client.new({ cli_path = cli_path })
local session = client:create_session()
local reply = session:send_and_wait("What is 2+2?")
print(reply.data.content)
session:destroy()
client:stop()
```

## C++

> Source: `cpp/include/copilot/client.h`

```cpp
#include <copilot/client.h>

int main() {
    auto client = copilot::Client(copilot::ClientOptions{.cli_path = cli_path});
    auto session = client.create_session({});
    auto reply = session.send_and_wait("What is 2+2?");
    std::cout << reply.content() << std::endl;
    session.destroy();
    client.stop();
}
```

## C

> Source: `c/include/copilot/copilot.h`

```c
#include <copilot/copilot.h>

int main(void) {
    copilot_client_t *client = copilot_client_new(cli_path);
    copilot_session_t *session = copilot_create_session(client, NULL);
    copilot_event_t *reply = copilot_send_and_wait(session, "What is 2+2?");
    printf("%s\n", copilot_event_content(reply));
    copilot_session_destroy(session);
    copilot_client_stop(client);
}
```

## R

> Source: `r/R/client.R`

```r
client <- CopilotClient$new(cli_path = cli_path)
session <- client$create_session()
reply <- session$send_and_wait("What is 2+2?")
cat(reply$data$content, "\n")
session$destroy()
client$stop()
```

## Perl

> Source: `perl/lib/GitHub/Copilot/Client.pm`

```perl
use GitHub::Copilot::Client;

my $client = GitHub::Copilot::Client->new(cli_path => $cli_path);
my $session = $client->create_session();
my $reply = $session->send_and_wait("What is 2+2?");
print $reply->data->{content}, "\n";
$session->destroy();
$client->stop();
```

## Haskell

> Source: `haskell/src/Copilot/Client.hs`

```haskell
import Copilot.Client (newClient, start, stop, createSession, sendAndWait, destroy)

main :: IO ()
main = do
    client <- newClient defaultOptions
    start client
    session <- createSession client defaultConfig
    reply <- sendAndWait session "What is 2+2?"
    putStrLn (seData reply)
    destroy session
    stop client
```

## Clojure

> Source: `clojure/src/copilot/client.clj`

```clojure
(require '[copilot.client :as client]
         '[copilot.session :as session])

(let [c (client/create {:cli-path cli-path})
      s (client/create-session c {})]
  (let [reply (session/send-and-wait s "What is 2+2?")]
    (println (:content (:data reply))))
  (session/destroy s)
  (client/stop c))
```

## Crystal

> Source: `crystal/src/copilot_sdk/client.cr`

```crystal
client = CopilotSDK::Client.new(cli_path: cli_path)
session = client.create_session
reply = session.send_and_wait("What is 2+2?")
puts reply.data["content"]
session.destroy
client.stop
```

## Nim

> Source: `nim/src/copilot_sdk/client.nim`

```nim
import copilot_sdk

let client = newCopilotClient(cliPath = cliPath)
let session = client.createSession()
let reply = session.sendAndWait("What is 2+2?")
echo reply.data["content"]
session.destroy()
client.stop()
```

## Julia

> Source: `julia/src/client.jl`

```julia
using CopilotSDK

client = CopilotClient(cli_path=cli_path)
session = create_session(client)
reply = send_and_wait(session, "What is 2+2?")
println(reply.data["content"])
destroy(session)
stop(client)
```

## Groovy

> Source: `groovy/src/main/groovy/com/github/copilot/CopilotClient.groovy`

```groovy
def client = new CopilotClient(cliPath: cliPath)
def session = client.createSession()
def reply = session.sendAndWait("What is 2+2?")
println reply.data.content
session.destroy()
client.stop()
```

## Zig

> Source: `zig/src/client.zig`

```zig
const copilot = @import("copilot");

pub fn main() !void {
    var client = try copilot.Client.init(.{ .cli_path = cli_path });
    defer client.deinit();
    var session = try client.createSession(.{});
    defer session.destroy();
    const reply = try session.sendAndWait("What is 2+2?");
    std.debug.print("{s}\n", .{reply.content orelse ""});
}
```

## OCaml

> Source: `ocaml/lib/client.ml`

```ocaml
let () =
  let client = Copilot.Client.create ~cli_path in
  let session = Copilot.Client.create_session client in
  let reply = Copilot.Session.send_and_wait session "What is 2+2?" in
  print_endline (Copilot.Event.content reply);
  Copilot.Session.destroy session;
  Copilot.Client.stop client
```

## Erlang

> Source: `erlang/src/copilot_client.erl`

```erlang
main() ->
    {ok, Client} = copilot_client:start(#{cli_path => CliPath}),
    {ok, Session} = copilot_client:create_session(Client, #{}),
    {ok, Reply} = copilot_session:send_and_wait(Session, <<"What is 2+2?">>),
    io:format("~s~n", [maps:get(<<"content">>, maps:get(<<"data">>, Reply))]),
    copilot_session:destroy(Session),
    copilot_client:stop(Client).
```

## D

> Source: `dlang/source/copilot/client.d`

```d
import copilot;

void main() {
    auto client = new CopilotClient(cliPath);
    auto session = client.createSession();
    auto reply = session.sendAndWait("What is 2+2?");
    writeln(reply.content);
    session.destroy();
    client.stop();
}
```

## F#

> Source: `fsharp/src/Client.fs`

```fsharp
open CopilotSDK

let client = CopilotClient(cliPath)
client.Start() |> Async.RunSynchronously
let session = client.CreateSession() |> Async.RunSynchronously
let reply = session.SendAndWait("What is 2+2?") |> Async.RunSynchronously
printfn "%s" reply.Data.Content
session.Destroy() |> Async.RunSynchronously
client.Stop() |> Async.RunSynchronously
```

## Visual Basic

> Source: `visualbasic/src/Client.vb`

```vb
Dim client As New CopilotClient(New CopilotClientOptions With {.CliPath = cliPath})
Await client.StartAsync()
Dim session = Await client.CreateSessionAsync(New SessionConfig())
Dim reply = Await session.SendAndWaitAsync("What is 2+2?")
Console.WriteLine(reply.Data.Content)
Await session.DestroyAsync()
Await client.StopAsync()
```

## V (Vlang)

> Source: `vlang/src/client.v`

```v
import copilot

fn main() {
    mut client := copilot.new_client(cli_path: cli_path)
    mut session := client.create_session()
    reply := session.send_and_wait('What is 2+2?')
    println(reply.data['content'])
    session.destroy()
    client.stop()
}
```

## Fortran

> Source: `fortran/src/copilot_client.f90`

```fortran
program hello_copilot
    use copilot_client
    use copilot_session
    implicit none

    type(client_t) :: client
    type(session_t) :: session
    type(event_t) :: reply

    call client_init(client, cli_path)
    call create_session(client, session)
    call send_and_wait(session, "What is 2+2?", reply)
    print *, trim(reply%content)
    call session_destroy(session)
    call client_stop(client)
end program
```

## Tcl

> Source: `tcl/lib/copilot/client.tcl`

```tcl
package require copilot

set client [copilot::client::new -cli_path $cli_path]
set session [copilot::client::create_session $client]
set reply [copilot::session::send_and_wait $session "What is 2+2?"]
puts [dict get $reply data content]
copilot::session::destroy $session
copilot::client::stop $client
```

## Objective-C

> Source: `objc/src/CPCopilotClient.m`

```objc
CPCopilotClient *client = [[CPCopilotClient alloc] initWithCliPath:cliPath];
[client start];
CPCopilotSession *session = [client createSession:[[CPSessionConfig alloc] init]];
CPSessionEvent *reply = [session sendAndWait:@"What is 2+2?"];
NSLog(@"%@", reply.content);
[session destroy];
[client stop];
```

## Ada

> Source: `ada/src/copilot-client.adb`

```ada
with Copilot.Client; use Copilot.Client;
with Copilot.Session; use Copilot.Session;

procedure Main is
   C : Client := Create (Cli_Path);
   S : Session := Create_Session (C);
   R : Event := Send_And_Wait (S, "What is 2+2?");
begin
   Put_Line (Content (R));
   Destroy (S);
   Stop (C);
end Main;
```

## Delphi

> Source: `delphi/src/Copilot.Client.pas`

```pascal
var
  Client: TCopilotClient;
  Session: TCopilotSession;
  Reply: TSessionEvent;
begin
  Client := TCopilotClient.Create(CliPath);
  Session := Client.CreateSession;
  Reply := Session.SendAndWait('What is 2+2?');
  WriteLn(Reply.Data.Values['content']);
  Session.Destroy;
  Client.Stop;
end;
```

## Shell / Bash

> Source: `shell/lib/session.sh`

```bash
source copilot.sh

copilot_start "$CLI_PATH"
copilot_create_session
copilot_send_and_wait "What is 2+2?"
echo "$COPILOT_SESSION_LAST_RESPONSE"
copilot_destroy_session
copilot_stop
```

## COBOL

> Source: `cobol/src/COPILOT-SESSION.cob`

```cobol
       IDENTIFICATION DIVISION.
       PROGRAM-ID. HELLO-COPILOT.

       PROCEDURE DIVISION.
           PERFORM COPILOT-INIT
           PERFORM COPILOT-CREATE-SESSION
           MOVE "What is 2+2?" TO WS-SEND-MESSAGE
           PERFORM COPILOT-SEND-AND-WAIT
           DISPLAY WS-EVT-DATA(1:WS-EVT-DATA-LEN)
           PERFORM COPILOT-DESTROY-SESSION
           PERFORM COPILOT-STOP
           STOP RUN.
```

## MATLAB

> Source: `matlab/+copilot/CopilotClient.m`

```matlab
client = copilot.CopilotClient('CliPath', cli_path);
session = client.createSession();
reply = session.sendAndWait('What is 2+2?');
disp(reply.data.content);
session.destroy();
client.stop();
```

## Solidity (off-chain orchestration)

```typescript
import { CopilotClient } from "copilot-sdk-supercharged";
import { auditContract } from "./audit";

const client = new CopilotClient();
await client.start();
const session = await client.createSession({
    systemMessage: { mode: "replace", content: "You are a Solidity auditor." }
});
const reply = await session.sendAndWait("Audit this contract for reentrancy.");
console.log(reply.data.content);
```
