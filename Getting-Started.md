# Getting Started

## Setup
Preparing an application for tracing using the *tracing-tape* format is straightforward.
First, you need to add the dependencies [tracing](https://docs.rs/tracing/0.1.40), [tracing_subscriber](https://docs.rs/tracing-subscriber/0.3.18), and [tracing-tape-recorder](https://docs.rs/tracing-tape-recorder/0.1.0) to your application using:
```
cargo add tracing tracing-subscriber tracing-tape-recorder
```
The *tracing-tape-recorder* builds on the *tracing_subscriber* crate which basically provides a flexible way to forward traces to multiple endpoints using layers.
For more information, see its [documentation](https://docs.rs/tracing_subscriber/).
All that is left to do is to create a subscriber with the *TapeRecorder* layer and set it as the global default subscriber:

```rust
use tracing::trace_span;
use tracing_subscriber::{fmt, layer::SubscriberExt, Registry};
use tracing_tape_recorder::TapeRecorder;

let subscriber = Registry::default().with(TapeRecorder::default());
let guard = tracing::subscriber::set_default(subscriber);

// ...

drop(guard);
```

That's it, all traces will now be recorded to a file called `{crate_name}-{timestamp}.tape` in the current working directory.

**Note:** it is preferred to use `set_default` instead of `set_global_default` to ensure the subsriber is dropped when the guard goes out of scope.
See [#7](https://github.com/soehrl/tracing-tape/issues/7) for more information.

### Simple Example
Let's assume we have the followig (somewhat trivial) program for calculating a bunch of Fibonacci numbers:

```rust
fn fib(n: u64) -> u64 {
    if n == 0 || n == 1 {
        n
    } else {
        fib(n - 1) + fib(n - 2)
    }
}

fn main() {
    for i in 0..20 {
        let result = fib(i);
    }
}
```

In order to trace it's execution, we can modify the program as follows:

```rust
use tracing::trace_span;
use tracing_subscriber::{fmt, layer::SubscriberExt, Registry};
use tracing_tape_recorder::TapeRecorder;

#[tracing::instrument]
fn fib(n: u64) -> u64 {
    if n == 0 || n == 1 {
        trace_span!("base case").in_scope(|| n)
    } else {
        trace_span!("recursion").in_scope(|| fib(n - 1) + fib(n - 2))
    }
}

fn main() {
    let subscriber = Registry::default()
        .with(TapeRecorder::default())
        .with(fmt::Layer::default());
    let guard = tracing::subscriber::set_default(subscriber);

    let result = fib(20);
    tracing::info!(result, fib = 20, "calculated fib");

    drop(guard);
}
```

Notice the `#[tracing::instrument]` attribute on the `fib` function which automatically creates a span for each invocation of the function that automatically captures its arguments.
Additionally, I added `trace_span!` calls to create spans for the base case and the recursive case and log messages to capture the result of the calculation using the `tracing::info!` macro.
For more information on how you can use the `tracing` crate, have a look at its [documentation](https://docs.rs/tracing/).

## Trace Deck
Trace Deck is the GUI for viewing trace files.
It can be installed locally using
```
cargo install trace-deck
```
or you can use the web application deployed at https://trace-deck.oehrl.dev.
Trace files can be loaded by either dragging them into the application or, when installed locally, using the
```
trace-deck <filename>
```
command.
After loading the trace you are greeted with the following view:
![trace-deck](https://github.com/user-attachments/assets/ff2ca5ac-0abe-4d19-9bc8-b44b0e486992)
The following section will describe the individual panes in more detail.

### Tape Timeline
![tape-timeline](https://github.com/user-attachments/assets/cc1f7e33-38c3-45cd-9027-2149a9156f5f)
In the middle of the window, you can find the `Tape Timeline` which shows a flame graph of all recorded spans.
You can drag the timeline using the left mouse button and zoom in and out using your mouse wheel or by doing a pinch gesture on your trackpad.
The currently visible range is displayed at the top of the timeline and is additionally visualized in the [global timeline](#global-timeline).
Changing the visible tine span here also affects the shown [log messages](#log-messages).
Hovering a span displays additional information such as its duration and parameters.
Clicking a span with the left mouse button selects it and displays its information in the [details pane](#details).

### Global Timeline
![global-timeline](https://github.com/user-attachments/assets/3417a849-6dcc-45fb-867a-7b995364017a)
The global timeline is located at the bottom of the window and displays all loaded tapes and highlights the currently visible range in the [tape timeline](#tape-timeline).

### Log Messages
![log-messages](https://github.com/user-attachments/assets/6c56f60c-afc9-4047-912e-ccd0a2e0c472)
On the right of the window you can find the log messages that occurred within the current the currently visible time range.

### Callsites
![callsites](https://github.com/user-attachments/assets/d1ecf65d-2a5f-47a7-bbb5-32e9b54ae2f7)

The callsite pane can be found in the top right and displays all types of log messages and spans.
Selecting a callsite will reveal more information in the [details pane](#details).

### Details
The details pane can be found in the bottom left of the window and displays information based in the currently selected item.

#### Callsite Details
![image](https://github.com/user-attachments/assets/05f95212-841e-44fb-92c9-9f257d5ab98a)

When selecting a callsite the details pane will show information about the source code location and the associated fields.
You can also change the color of callsites here.
For spans it also shows additional statistics and a button that will plot the [span durations](span-duration-plot) in a new window.

### Span Duration Plot 
![image](https://github.com/user-attachments/assets/aaf7b5e7-0be2-43de-b19b-c628698e4a8d)

Span duration plots are opened using the `Plot` button in the [details pane](#callsite-details) of the corresponding callsite.
It shows a bar plot of all spans of the corresponding type within the currently selected time range.
Clicking on a bar will change the currently selected time range to its duration.
This way, you can click on an outlier in this plot and see what caused this in the [tape timeline](#tape-timeline).

## Advanced

### Multiple Threads
![multiple threads](https://github.com/user-attachments/assets/675f8ce2-7800-4769-98b7-c20bf7252dd8)

When spans are recorded on multiple threads the [tape timeline](#tape-timeline) will show a separate row for each thread.
Currently, thread names are not yet recorded ([example using multiple threads](https://github.com/soehrl/tracing-tape/blob/main/tracing-tape-recorder/examples/multiple_threads.rs)).


### Multiple Tapes
<img width="1624" alt="image" src="https://github.com/user-attachments/assets/de408a2d-4aeb-49e2-82e6-fb2f714c3645">

You can load multiple tape file simultaneously by dragging multiple files into the trace-deck window or calling the trace-deck command with multiple files.
In that case, the global timeline will show an overview of all tape time ranges and the application will open a timeline and message pane for all tapes.
The individual timelines are synced, it is easy to correlate the events of multiple applications which can be very useful for client/server applications.
Such an example configuration can be found in the examples folder ([fib_server](https://github.com/soehrl/tracing-tape/blob/main/tracing-tape-recorder/examples/fib_server.rs), [fib_client](https://github.com/soehrl/tracing-tape/blob/main/tracing-tape-recorder/examples/fib_client.rs)).