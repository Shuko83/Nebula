# 🚀 Nebula

<img src="NebulaStudio/resources/nebula.svg" width="96" alt="The logo of Nebula">

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Shuko83_Nebula&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Shuko83_Nebula)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=Shuko83_Nebula&metric=coverage)](https://sonarcloud.io/component_measures?id=Shuko83_Nebula&metric=coverage)

**Nebula** is a C++ framework for building modular applications by assembling dynamic components.

It enables developers to construct software systems by combining reusable building blocks (*components*) provided by extensible plugins. Each component exposes configurable properties and communicates with others through explicit connections.

New to Nebula? The [wiki](https://github.com/Shuko83/Nebula/wiki) walks you through it step by step: getting started, a first plugin, assembling in NebulaStudio, running and shipping an application. This README is the reference it relies on.

---

## ✨ Features

- 🔌 **Plugin-based architecture**  
  Load and extend functionality dynamically via plugins.

- 🧩 **Component-oriented design**  
  Build applications by assembling independent components.

- ⚙️ **Runtime configuration**  
  Components expose `Q_PROPERTY` for introspection and configuration.

- 🔗 **Flexible connections**  
  Components interact through explicit bindings.

- 💾 **Project serialization**  
  Save and load full application state using `.nbp` files.

- ▶️ **Applications of a galaxy**  
  `NebulaApplication` loads a project file and runs it: the `main` of an application is two lines.

- 🗂️ **User settings**  
  Keep the values the user of an application gives some properties, from one run to the next, in settings files.

- 🧰 **Standard components**  
  Plugins shipped with Nebula for any application: a log, which drives the one of the application while it runs, and a history of what can be undone and redone, which NebulaStudio keeps its edits in.

---

## 🧠 Core Concepts

| Concept     | Description |
|------------|------------|
| Plugin     | Provides component implementations |
| Component  | A reusable functional unit |
| Instance   | A runtime instantiation of a component |
| Binding    | A connection between components |
| Project    | A full application definition |
| Settings file | The properties of instances whose values the user keeps from one run to the next |
| Galaxy     | A project placed in another one as a single instance, as many times as wanted, and edited through any of them |
| Stargate   | What a galaxy exposes once placed: interfaces and properties of its instances |

The common vocabulary of the framework, Nebula, Univers, Galaxy, Astre, Comet and Stargate, is defined in the [glossary](docs/glossary.md), with the name each of these notions has in the code today.

---

## 🔌 Writing a Plugin

A plugin is declared with `nebula_add_plugin`, available once `Core` is added, or found in an installed Nebula (see [Building a plugin outside Nebula](#building-a-plugin-outside-nebula)). CMake generates its metadata and its class, `<NAME>` in `<NAME>.h`, in which its components are registered (see below): the plugin only writes its components. That class is the plugin itself, the factory of its components: its root object, which implements `Nebula::IPlugin`, `components()` listing them and `create(name)` creating one.

```cmake
nebula_add_plugin(
    NAME Network
    DESCRIPTION "TCP and UDP components"   # optional
)
```

It accepts every keyword of `cmu_add_target` ([CMakeUtils](CMakeUtils/README.md)) and creates a `MODULE` library `Nebula::<NAME>` linked to `Nebula::Core`, named `<NAME>.nbdl` (Nebula DLL) and written to `plugins/` next to the executables (`CMAKE_RUNTIME_OUTPUT_DIRECTORY`, else `<build>/bin`). It is installed in `plugins/` next to each application too (`cmu_plugins_dir` of CMakeUtils); `set(cmu_plugins_dir "")` before the call keeps a plugin out of it. Its metadata is embedded in the binary and read without loading it:

| Key           | Value                                                                        |
| ------------- | ---------------------------------------------------------------------------- |
| `id`          | `<cmu_organization>.<PROJECT_NAME>.<NAME>`, e.g. `FabienDG.Nebula.Network` |
| `name`        | `NAME`                                                                       |
| `description` | `DESCRIPTION`, empty when not given                                          |
| `version`     | `VERSION`, else `PROJECT_VERSION` followed by `cmu_version_suffix`, else `0.0.0` |
| `coreVersion` | Version of `Core` the plugin is built against                                |

Its build date (`__DATE__` and `__TIME__`) is read when it is loaded. `NEBULA_PLUGIN_ID` holds the id while the plugin compiles.

`Nebula::PluginManager` finds and loads the plugins:

```cpp
Nebula::PluginManager plugins;
for(const Nebula::PluginInfo& info : plugins.scan()) // <application dir>/plugins, nothing is loaded
{
    qInfo() << info.id << info.version << info.description;
}
plugins.load(QStringLiteral("FabienDG.Nebula.Network"));
qInfo() << plugins.plugin(QStringLiteral("FabienDG.Nebula.Network"))->buildDate;
```

`scan()` skips, with a warning, the files that are not Nebula plugins, the plugins built against another major version of `Core` or a newer one, and the ids already found. `addFile(filePath)` adds a single plugin, anywhere on the disk, with the same checks; it tells why a file cannot be added through `errorString()`. Loading a plugin registers its components. `unload(pluginId)` forgets them and destroys its root object: none of its components may still be instantiated then, which `Universe::unloadPlugin()` sees to. A `PluginManager` unloads the plugins it loaded when it is destroyed: it has to outlive their components, as the one of a `Universe` does. An unloaded plugin can be loaded again, but its library stays in memory until the application exits: its file cannot be replaced meanwhile, and loading it again does not read the file again.

The [exemple](exemple/) folder holds `ExamplePlugin`, a plugin providing the `Greeter` component, `WidgetsPlugin`, next to it, whose components make the main window of an application (see [NebulaStudio](#-nebulastudio)), and `ExampleApp`, which loads the plugins next to it, lists their components and runs a `Greeter`, whose interface it follows: run it from `<build>/bin` (`<build>/bin/<config>` with Visual Studio).

### Building a plugin outside Nebula

An installed Nebula comes with `nebula_add_plugin`, its templates and the CMakeUtils it relies on: a project of its own only has to find the package.

```cmake
cmake_minimum_required(VERSION 3.19)
project(Acme VERSION 1.0.0 LANGUAGES CXX)

set(cmu_organization "AcmeCorp")   # first part of the plugin ids: AcmeCorp.Acme.Network

find_package(Nebula 3.0 REQUIRED COMPONENTS Core)

add_subdirectory(Network)          # nebula_add_plugin(NAME Network), its sources in Network/src
```

Point `CMAKE_PREFIX_PATH` at the package: `<build>/package`, staged after each build of Nebula, the prefix `cmake --install` wrote it to, or the unzipped package of a [release](https://github.com/Shuko83/Nebula/releases). `find_package` defines `Nebula::Core` and `nebula_add_plugin`, and includes CMakeUtils unless the project already did: call it after `project()`, in the root `CMakeLists.txt`, with the `cmu_*` variables set before it. Qt is found as in any project, through `CMAKE_PREFIX_PATH` or the `QTDIR` environment variable.

The plugin is written to `<build>/bin/plugins` (`<build>/bin/<config>/plugins` with Visual Studio): copy it to `plugins/` next to an application, or open it from NebulaStudio with **Open plugin...**. Its `coreVersion` is the version of the installed `Core`, whatever the version of its project. Build it in a configuration Nebula was installed in: Qt does not load a `Debug` plugin into a `Release` application, nor the other way round.

Installed with `-Dcmu_install_mode=PACKAGE`, Nebula is a single prefix whose package has no components: `find_package(Nebula 3.0 REQUIRED)`.

The zip of a release, and the folder in it, are named after what its binaries are built for and with, `Nebula_<version>_<platform>_<compiler>_Qt<major>.<minor>`: `Nebula_3.0.0_win-x64_msvc2022_Qt6.12.zip` is built for 64-bit Windows with Visual Studio 2022 and Qt 6.12, as a plugin built against it should be. The binaries keep their own names (`NebulaStudio.exe`, `Core.dll`, `<NAME>.nbdl`); on Windows, the **Details** tab of their properties tells the rest: their description is their name followed by their platform, their compiler and their Qt, `NebulaStudio (win-x64, MSVC 19.44.35211.0, Qt 6.12.0)`, which Windows shows as the name of NebulaStudio in the Task Manager as well, and their version is the one of the project. `-DNEBULA_VERSION_SUFFIX=-rc0`, a dash then letters or digits, builds a `3.0.0-rc0`: the suffix follows the numbers of `project()` in the details of each binary, in the version NebulaStudio tells and in the names of the package and of the installer of NebulaStudio, see [NebulaStudio](#-nebulastudio).

---

## 🧩 Writing a Component

A component belongs to a plugin. It derives publicly from `Nebula::Component`, its name ends with `Component`, `MainWindowComponent` say, and it registers itself in the class of its plugin. It creates the objects it is made of itself, when it is constructed: a window, a timer, a class of its own holding its logic. It tells what can be set and followed with `Q_PROPERTY`, signals and `Q_CLASSINFO`, and meets the other components through the interfaces it provides and consumes, see below. The class of its plugin knows nothing of its objects: it only lists and creates the components of the plugin.

```cpp
// MainWindowComponent.h
class MainWindowComponent : public Nebula::Component
{
    Q_OBJECT
    Q_CLASSINFO("description", "The main window of the application, which other components fill") // optional
    Q_CLASSINFO("category", "Widgets")                                                               // optional
    Q_PROPERTY(QString title READ title WRITE setTitle NOTIFY titleChanged)
    ...
  private:
    QMainWindow m_window; // Created with the component, destroyed with it
};

// MainWindowComponent.cpp
#include "WidgetsPlugin.h" // The class of the plugin, generated by nebula_add_plugin(NAME WidgetsPlugin)

NEBULA_REGISTER_COMPONENT(WidgetsPlugin, MainWindowComponent);
```

The plugin class is generated by `nebula_add_plugin`, named after the plugin (a `NAME` that is not a C identifier has its other characters replaced by `_`), in the build directory, which the plugin includes: it has nothing in it to write. Its components register in it as its library loads, before Qt creates it as the root object of the plugin. Registering a component in a class that does not derive publicly from `Nebula::Plugin<itself>` does not compile. `NEBULA_PLUGIN`, with which a plugin declared its class until 1.0.0, no longer compiles and tells to remove that class, once what its `build()` functions created, in a plugin written before 1.0.0, is created in the constructor of each component.

`Nebula::ComponentFactory::instance()` knows the components of the loaded plugins, read from their `QMetaObject` without instantiating them:

| Info          | Value                                                                    |
| ------------- | ------------------------------------------------------------------------ |
| `id`          | `<plugin id>.<name>`, e.g. `FabienDG.Nebula.ExamplePlugin.Greeter`     |
| `name`        | Class name, without its namespace                                        |
| `description` | `Q_CLASSINFO("description", ...)`, empty when not given                  |
| `category`    | `Q_CLASSINFO("category", ...)`, empty when not given                     |
| `properties`  | Its `Q_PROPERTY`, including those of its base classes up to `Component`  |

The factory has the plugin of a component create it, and is the way to instantiate one: the plugin instantiates a class its registration derives from the component, whose destructor ends what the component provides and consumes before the component's own members are destroyed. A component created otherwise, `new Greeter`, would still compile, but would tell those that consume its interfaces once these members are gone. A component therefore needs a default constructor and cannot be `final`; registering a class that does not derive publicly from `Nebula::Component`, or lacks `Q_OBJECT`, does not compile either.

```cpp
std::unique_ptr<Nebula::Component> greeter =
    Nebula::ComponentFactory::instance().create(QStringLiteral("FabienDG.Nebula.ExamplePlugin.Greeter"));
greeter->setProperty("recipient", QStringLiteral("Nebula")); // Editing: being configured
greeter->start();                                               // Running
greeter->stop();                                                // Editing
```

A component has two modes: `Editing`, in which it is created, its properties set and its interfaces bound, and `Running`. Each step calls a hook the component can override (`onStart()`, `onStop()`); `onStart()` can refuse it by returning `false`. `stateChanged()` is emitted on every change.

A component also provides interfaces: pointers it makes available under a name, such as a `QWidget`, a class of its plugin, or both. It declares each one with `provideInterface<T>(name)` when it is built, so that it is known before the component runs, and calls it again with the pointer once it has one:

```cpp
Greeter::Greeter()
{
    provideInterface<IGreeter>(QStringLiteral("greeter")); // Declared: listed, but unavailable
}

void Greeter::setGreeter(IGreeter* greeter) // Called by its logic
{
    provideInterface<IGreeter>(QStringLiteral("greeter"), greeter); // Available; withdrawn with nullptr
}
```

`provideInterface()` is protected: only the component provides its interfaces. `T` is the type the pointer is retrieved with and is always written: `provideInterface<QWidget>(name, label)` provides a `QLabel` as a `QWidget`. A name keeps the type it was declared with.

The pointer can change while the component lives. Providing another one emits `interfaceUnavailable(name)`, replaces the pointer, then emits `interfaceAvailable(name)`; `interfaceUnavailable()` is also emitted when the interface is withdrawn and when the component is destroyed. Whoever retrieved the pointer stops using it then.

```cpp
for(const Nebula::InterfaceInfo& provided : component->providedInterfaces())
{
    qInfo() << provided.name << provided.type.name() << provided.available; // "greeter" IGreeter* false
}
IGreeter* greeter = component->providedInterface<IGreeter>(QStringLiteral("greeter")); // nullptr while unavailable
```

A component consumes interfaces the same way: `consumeInterface<T>(name, member, onAvailable, onUnavailable)` declares, when it is built, that one of its members is the pointer it gets under a name. The member is `nullptr` until the interface is bound to one another component provides, and that one is available:

```cpp
Window::Window()
{
    consumeInterface<QWidget>(
        QStringLiteral("content"), m_content,  // QWidget* m_content
        [this] { emit contentAvailable(); },   // m_content is set
        [this] { emit contentUnavailable(); }); // m_content is about to be set back to nullptr
}
```

Both callbacks are optional. `onUnavailable` is called while the member still points to what it has to let go of: when the provider withdraws or replaces its pointer, when the interface is unbound, and when one of the two components is destroyed.

A component that does not work without an interface it consumes says so with `Nebula::InterfaceRequirement::Mandatory`, after the member; interfaces are `Optional` otherwise. It is only told to who assembles components, by the `requirement` of `consumedInterfaces()`, and NebulaStudio marks the interface with an asterisk: nothing checks it, and the component starts without it all the same. `unboundMandatoryInterfaces()` names those of its mandatory interfaces that are bound to nothing: a component is operational when there is none, and NebulaStudio shows those that are not.

```cpp
consumeInterface<QWidget>(
    QStringLiteral("content"), m_content, Nebula::InterfaceRequirement::Mandatory,
    [this] { emit contentAvailable(); }, [this] { emit contentUnavailable(); });
```

A component can also consume a list of interfaces of a type, to which several interfaces other components provide are bound, the observers of a subject, say: `consumeInterfaceList<T>(name, member, onInserted, onRemoved)`, `member` being a `QList<T*>`, which holds the pointers of those that are available, in the order they were bound. `onInserted` is called with a pointer once it is in the list, `onRemoved` with one before it leaves the list, the last time it can be used, in the same cases as `onUnavailable`. `Nebula::InterfaceRequirement::Mandatory`, after the member, says that the component needs one of them at least:

```cpp
Subject::Subject()
{
    consumeInterfaceList<IObserver>(
        QStringLiteral("observers"), m_observers, // QList<IObserver*> m_observers
        [this](IObserver* observer) { observer->update(m_state); }, // In m_observers
        [](IObserver* observer) { observer->update({}); });         // About to leave m_observers
}
```

`bindInterface()` binds what a component consumes to what another one provides, whatever their names, as long as they have the same type; an interface can be provided to several consumers, and a consumer is bound to one provider at a time, but for a list, to which each binding adds one, after the others, and which is not bound twice to the same interface:

```cpp
window->bindInterface(QStringLiteral("content"), *ticker, QStringLiteral("display")); // false when it cannot be
window->unbindInterface(QStringLiteral("content")); // false while it, or what it is bound to, runs
subject->unbindInterface(QStringLiteral("observers"), *observer, QStringLiteral("observer")); // That one only
```

Bindings are made while the components are edited: an application is not assembled while it runs. `bindInterface()` returns `false` while the consumer, the provider, or what the interface is bound to runs (`ComponentState::Running`), and both `unbindInterface()` return `false` then, changing nothing; otherwise, `unbindInterface()` returns `true`, even when there was nothing to unbind. Only Core unbinds meanwhile: an interface a component removes, see below, and a component destroyed.

`consumedInterfaces()` lists what a component consumes, as `providedInterfaces()` does, `list` telling a list apart, `binding(name)` tells what one of them is bound to, the provider and the name it provides it under, `bindings(name)` what a list is bound to, in its order, and `interfacesChanged()` is emitted whenever an interface is declared, bound or unbound, or becomes available or unavailable, on either side.

A component can also answer for the properties of the objects it is made of, a widget of its logic, say, with `addPropertiesForQObject()`, which only the component calls, as it does for its interfaces:

```cpp
void Ticker::setDisplay(QWidget* display) // Called by TickerLogic, which owns the display
{
    provideInterface<QWidget>(QStringLiteral("display"), display);
    addPropertiesForQObject(display, QStringLiteral("Display"));
}
```

NebulaStudio then edits the properties the object declares with `Q_PROPERTY`, base classes included, under those of the component, and a project holds their values with those of the component. Not `objectName`, nor the properties declared `DESIGNABLE false` or `STORED false`, as the visibility of a widget is. They are edited in a group titled with the name, shared by the objects added with the same one, or right after the properties of the component when no name is given. `propertyObjects()` lists the objects added, each for as long as it lives, and `propertyObjectsChanged()` is emitted when one is added or destroyed. A component adds its objects when it is built: a project sets the properties of the objects it finds when it is opened.

What a component provides, consumes and is made of can also depend on one of its properties: the labels it provides, as many as its `count`, say. As the property is set, the component declares the interfaces it gains with `provideInterface()` and adds the properties of their objects with `addPropertiesForQObject()`; it removes those it loses with `removeProvidedInterface(name)`, while the pointer still refers to something, then destroys their objects, which takes their properties away:

```cpp
void LabelsComponent::addLabel() // As its count increases
{
    const QString name = QStringLiteral("label%1").arg(count() + 1);
    Label& label = *m_labels.emplace_back(std::make_unique<Label>(name)); // A QObject holding a QLabel and its text
    addPropertiesForQObject(&label, name);
    provideInterface<QWidget>(name, &label.widget());
}

void LabelsComponent::removeLabel() // As its count decreases: the last one first
{
    removeProvidedInterface(QStringLiteral("label%1").arg(count())); // While the label still exists
    m_labels.pop_back();
}
```

`removeProvidedInterface()` tells what is bound to the interface that it is unavailable, as `interfaceUnavailable(name)` does, then unbinds it and emits `interfaceRemoved(name)`: a list keeps its other bindings. `removeConsumedInterface(name)` unbinds an interface the component consumes, telling `onUnavailable`, and forgets it. Both are protected, do nothing for a name the component does not have, and unbind while the components run too, as a settings file changes the property. A project gives a component its properties in the order it declares them, then the properties of its objects, then its bindings: the property that tells what it has is declared before those that depend on it, and the objects and interfaces it gives are there to be set and bound. Such a property is best left out of the settings files: what it takes away while the application runs loses its links, which stopping it does not bring back.

A component that writes files of its own can write them as Nebula writes its settings files and NebulaStudio its projects, with `Nebula::WholeFile::write()` (`Nebula/Application/WholeFile.h`): the file is written whole or not at all, by `QSaveFile`, its directory created when needed. On Windows, a file is not replaced while another handle is open on it, which merely looking at it opens for a moment: `QFileInfo`, a `QFileSystemWatcher` following the file, an antivirus. A replacement refused is therefore attempted again, ten times at most (`Attempts`), 10 ms apart (`Pause`), before the writing is told to have failed:

```cpp
QString error;
if(!Nebula::WholeFile::write(filePath, QJsonDocument(json).toJson(), error))
{
    qCWarning(lcClock) << filePath << "cannot be written:" << error;
}
```

---

## 🧰 Standard Plugins

Nebula ships plugins whose components serve any application. `StandardPlugin` (`FabienDG.Nebula.StandardPlugin`, with the version of Nebula) is built with NebulaStudio and the example applications, to `plugins/` next to them, and installed in `plugins/` next to each application of the package.

The interfaces its components provide are in `Nebula::Standard`, a library of headers only, in `Plugins/Standard/include/Nebula/Standard/`. A plugin links it to consume them, since a plugin, a `MODULE`, cannot be linked itself. Outside Nebula:

```cmake
find_package(Nebula 3.0 REQUIRED COMPONENTS Core Standard)

nebula_add_plugin(
    NAME Network
    LINK_LIBRARIES PRIVATE Nebula::Standard
)
```

### The log

`LogComponent` (category Diagnostics) is the log of the application. It provides two interfaces from its construction:

| Interface | Type | What it is |
| --- | --- | --- |
| `log` | `Nebula::ILog` | What a component writes its messages with: `write(level, message, source)` and its shortcuts `debug()`, `info()`, `warning()` and `critical()`. `source` tells who writes, the name of its instance say, and comes before the message, followed by `: `. `isWritten(level)` tells whether a message would be written, so that one that would not is not built |
| `logControl` | `Nebula::ILogControl` | What drives the log while the application runs: `startLogging()`, `stopLogging()`, `isLogging()`, `setLevel(level)` and `level()` |

`Nebula::LogLevel` is `Debug`, `Info`, `Warning` or `Critical`, the least severe first. A level stands for itself and those after it. `logLevelName()` and `logLevelNamed()` give the names `--log-level` gives them. There is no `Fatal`: a component does not end the application by writing a message.

| Property | At first | What it is |
| --- | --- | --- |
| `logging` | `true` | Whether messages are written, but those under `level` |
| `level` | `debug` | The name of the least severe level written, whatever its case. A name of no level is refused with a warning |
| `category` | `log` | The category of the messages written through `log`. An empty one is refused with a warning |

The messages go to Qt's journal, under its category, at the matching type of Qt. They go where the application writes its own: for a `NebulaApplication`, its console, `--log-file` and `logger`.

```cpp
// In a component that consumes the log, Nebula::ILog* m_log being one of its members:
consumeInterface<Nebula::ILog>(QStringLiteral("log"), m_log);
// ...
if(m_log != nullptr)
{
    m_log->info(QStringLiteral("Connected to %1").arg(host), objectName());
}
```

**Its level is the one of the whole process.** While it runs, `level` and `logging` hold for every message of the application: those of every plugin, of Core, of the application and of Qt, not only those written through `log`. A message under `level` is not written, and none is while `logging` is false, but a fatal one, which Qt does not let be disabled. What drives it through `logControl` drives the log for everyone.

- It installs a category filter of Qt (`QLoggingCategory::installFilter()`), which calls the one before it, then disables what is under its level. The rules of the application, `--log-level` and `QT_LOGGING_RULES`, still apply: a message is written only when both let it.
- While it is edited, in NebulaStudio say, it filters nothing: its properties hold from `start()` on. A component started before it, or stopped after it, writes its messages as the rules of the application alone tell. Started from NebulaStudio, it filters the messages of NebulaStudio too, which runs it in its own process.
- Several running instances share the level. The one that starts gives its own to the others, and driving one changes the properties of all. The filter goes with the last one to stop, unless another filter was installed after it and calls it: it then lets everything pass.
- Driving it changes its properties, which notify it. A settings file that holds them keeps what the user chose from one run to the next. Without one, `stop()` gives back their values of edition, as for any property.

### The history

`HistoryComponent` (category Edition) keeps what the application does that can be undone. It provides one interface from its construction:

| Interface | Type | What it is |
| --- | --- | --- |
| `history` | `Nebula::IHistory` | What an action is pushed to rather than done directly: `push(command)` executes it, then keeps it as the last one to undo; `undo()` undoes the last one kept, one step at a time, and `redo()` executes again the last one undone, each returning whether it did anything; `clear()` forgets them all, when what they act on is replaced, a document opened say; `isUndoActive()` and `isRedoActive()` tell whether `undo()` and `redo()` do anything, for what offers them to be disabled meanwhile |

An action is a `Nebula::Command` (`Nebula/Standard/Command.h`): its `label`, a few words to show (`Add Sensor1`), `execute()`, which does it, and `undo()`, which undoes it. The history executes it once as it is pushed, then undoes it and executes it again as many times as asked, each time from the state the other one left: what it acts on is best found again by what does not change across those, a name say, rather than by a pointer. A `Nebula::CompositeCommand` makes one step of several commands, which `execute()` does in their order and `undo()` undoes the other way round: the removal of a component and of its links, say. A command whose subject is gone, a document closed, tells it with `isObsolete()`: the history drops it rather than undo or execute it.

| Property | At first | What it is |
| --- | --- | --- |
| `maxSize` | `100` | How many commands it keeps at most, those undone included: beyond, the oldest done go first, then the undone furthest from being redone. `0` keeps none; a negative one is refused with a warning |
| `undoActive` | `true` | Whether `undo()` does anything |
| `redoActive` | `true` | Whether `redo()` does anything |

- Pushing a command after an undo forgets those undone: they can no longer be redone.
- A command pushed while another one is executed or undone is executed without being kept, with a warning, and `undo()` and `redo()` do nothing meanwhile. `clear()` meanwhile waits for the command running to be done.
- It works whatever its state, edited as running; once it stops, it forgets what was done while it ran.

```cpp
// A command that names its instance, found again by its name.
class Rename : public Nebula::Command
{
  public:
    Rename(Nebula::Universe& application, QString from, QString to)
        : Command(QStringLiteral("Rename %1 to %2").arg(from, to)), m_application(application),
          m_from(std::move(from)), m_to(std::move(to))
    {
    }
    void execute() override { m_application.rename(*m_application.component(m_from), m_to); }
    void undo() override { m_application.rename(*m_application.component(m_to), m_from); }

  private:
    Nebula::Universe& m_application;
    QString m_from;
    QString m_to;
};

// In a component that consumes the history, Nebula::IHistory* m_history being one of its members:
consumeInterface<Nebula::IHistory>(QStringLiteral("history"), m_history);
// ...
m_history->push(std::make_unique<Rename>(application, QStringLiteral("Greeter1"), QStringLiteral("Hello")));
```

NebulaStudio keeps what is edited in it in a `HistoryComponent`, see Undo and redo below.

---

## 🔨 NebulaStudio

`NebulaStudio` is the application that assembles applications from the components of the plugins, live.

Each [release](https://github.com/Shuko83/Nebula/releases) has an installer of NebulaStudio for Windows, next to its zip, named as the zip is after what it is built for and with: `NebulaStudio_3.0.0_win-x64_msvc2022_Qt6.12_setup.exe`. It installs NebulaStudio with what it needs to start, and nothing else: the DLLs of Nebula, of Qt and of the compiler, the plugins of its galaxy, `StudioPlugin` and `StandardPlugin`, in `plugins/`, and its galaxy in `scene/`. It installs it for the user who runs it, without asking to be an administrator, in `%LOCALAPPDATA%\Programs\NebulaStudio`, unless its first page, or `/ALLUSERS`, asks for all the users, in `Program Files`: NebulaStudio cannot write there, and its dialogs, which start from `scene/` next to it, have to be pointed somewhere else. It adds NebulaStudio to the Start menu and to **Settings** > **Apps**, where it is uninstalled; projects saved next to it stay. Installing another version replaces the one installed, in its folder. Plugins built against the zip of the same release are opened in it with **Open plugin...**, or copied to its `plugins/`. From a build, `cpack -C Release` builds it, with [Inno Setup](https://jrsoftware.org/isinfo.php) 6.

It is a `NebulaApplication`, see Running an Application below, that runs its own galaxy, `scene/NebulaStudio.nbp` next to it, see [NebulaStudio, a galaxy](#nebulastudio-a-galaxy) below: it takes the options of any, `--plugin-dir`, `--plugin-root`, `--galaxy-dir`, `--log-level`, `--log-file`, `--console`, `--help` and `--version`, then the project file to open, which it gives to the instance `Project` of its galaxy. When its galaxy cannot be found, loaded or given that project, a box tells why, and NebulaStudio ends.

It starts with a splash screen, in the colors of its theme: the version of Nebula, the Qt and the compiler NebulaStudio was built with and when, its copyright and its license. It stays over its main window for two seconds, or until it is clicked.

Its main window gives most of its room to the edition zone, on its left, which takes what the window gains as it grows; the problems are under it. On its right, the components, the galaxies and the plugins are in tabs, **Components** first, the one shown at first, then **Galaxies** and **Plugins**, above the properties of the instance selected, and, under them, the overview of the edition zone. Dragging between them resizes them. A component, or a galaxy, dragged from its tab hides that right side as soon as it leaves it, the edition zone taking its room, until it is dropped, or the drag given up: it comes back then. What the edition zone shows stays where it is meanwhile, the right side only uncovering it, and covering it again as it comes back; the instance just dropped where it comes back stays in view, the edition zone scrolled for it.

For now, it lists:

- in the **Plugins** tab, the plugins of `plugins/` next to it, and those of the directories given on its command line, each with `--plugin-dir`: `NebulaStudio --plugin-dir <directory> --plugin-dir <another one>`, scanned after `plugins/`, in their order, a plugin found again being skipped. A viewer shows the selected one: its metadata, its state, a **Load** button and an **Unload** one; **Open plugin...** loads a plugin from anywhere on the disk. Unloading a plugin takes its components off the list of components. When instances of them are in the edition zone, NebulaStudio names them and asks first: they are removed with the plugin, with their links, or nothing is done. A plugin is not unloaded while the application runs: **Unload** is disabled until it is stopped. An unloaded plugin is loaded again with **Load**, or by opening a project that needs it; its file stays in use until NebulaStudio is closed, so a plugin built again is only read by the next NebulaStudio;
- next to the plugins, in the **Galaxies** tab, the galaxies of a directory, `scene/` next to NebulaStudio until **Choose directory...** gives another one: each project file there is a galaxy, named after its file, the icon of the Galaxy beside it. A galaxy is **Loadable** when its file can be read and NebulaStudio knows each of its plugins, found by their id among those it lists, loaded or not; otherwise a warning mark beside its state tells why: **Missing plugins**, or **Unreadable**, which is dimmed as well. The viewer of the selected one shows its name, its description, its file, its plugins and its state; in amber, the plugins it misses, whose components are left out when it is opened or placed, to open with **Open plugin...** or to give with `--plugin-dir`, or why its file cannot be read. **Open**, or double-clicking a galaxy whose file can be read, opens it in place of the application, once its changes are saved or given up, as **Open...** does, with what of it can be opened, the rest told: see Project file below; not while the application runs. The list follows the directory as its files are added, removed, renamed or saved, and a plugin opened with **Open plugin...** makes the galaxies that missed it loadable at once. Only the id of a plugin counts here: the `file` the project gives it is not looked at, unlike when the project is opened. A galaxy whose file can be read is dragged into the edition zone as a component is, without the components of the plugins it misses, see below; one whose file cannot be read cannot be;
- in the edition zone, the galaxies placed there: a galaxy dropped from the **Galaxies** tab is placed in the application as one component, a Galaxy, as many times as wanted, each named after it and a number (`Hello1`, `Hello2`...) and with its own components, those of its file, bound as its file binds them and with the values it gives them; the plugins it needs are loaded then, by their id. Its item shows the icon of the Galaxy before the name of its galaxy, and its tooltip its file and its description. A galaxy that holds itself, directly or not, or the project it is dropped into, is refused, which the status bar tells. Otherwise it is placed with all its file holds that can be: without the components of a plugin NebulaStudio does not know, or cannot load, nor what was bound to them or exposed of them, nor a galaxy whose file cannot be read; the status bar tells what it misses, and it is shown as an instance that does not work, see below. Its interfaces are those its stargates expose, see below, bound as those of any instance, and selecting it shows, on the right of the edition zone, the properties they expose, under the names they expose them as, which are edited there for this instance only: the same properties, on the same objects, as those of its components. When an interface it consumes is needed by one of its components, the galaxy needs it too: bound to nothing, it is shown as an instance that does not work. Double-clicking it below its name, or **Open galaxy** in its context menu, shows it in place of the application: its components, their links, its settings files, its stargates and its zones, where its file shows them. A path above the edition zone, **Application** › `Home1` › `Hello1`, tells where it is and goes back to any level; a galaxy it holds opens the same way. It runs with the application, its components started in their order. Its settings files are among those of the application, named after it, as each instance has them: `settings.json` of `Hello1` is written as `Hello1.settings.json`, and is renamed with it. Unloading a plugin removes the galaxies that hold one of its components, after the question; the application is shown again when the galaxy shown goes;
- a galaxy opened is edited there as the application is: components and galaxies dropped, linked, renamed, colored and removed, zones, properties, settings files and stargates. What is changed there is changed in its file once it is saved, for every instance of it: **Save Galaxy** (Ctrl+Alt+S), in the **File** menu or at the end of the path, writes it to its file, then reads each instance of that file in the application again from it, the one edited included. Each keeps its name, the values of the properties it exposes and what is bound to its interfaces, under the names they still have; what one could not keep, a link to an interface its stargates no longer expose, say, is told in a message box. The values of the properties the galaxy exposes are written as the instance edited has them: those of the instances placed from then on, the others keeping theirs. Leaving a galaxy changed since it was shown, through the path, **New**, **Open...**, the list of problems or by closing NebulaStudio, asks whether to save it: **Save** saves it as **Save Galaxy** does, **Discard** reads it again from its file, and **Cancel** stays in it; a galaxy further down the path is asked about first. A galaxy placed without what could not be restored of its file is only saved, by **Save Galaxy** or when it is left, once a question that tells what its file is about to lose is answered **Save**: what it misses is left out of its file then, and its instances, read again, miss nothing more. A stargate changed in a galaxy opened changes the galaxy at once, where it is placed: an interface exposed is one more of the galaxy, one renamed is still bound to what it was bound to, and one removed is no longer bound to anything; the other instances have it once it is saved. A galaxy dropped into a galaxy that it would hold, directly or not, is refused. A settings file added in a galaxy is named as its file names it, `settings.json`, `settings2.json`..., each instance writing its own, named after it: its dialog edits that name, and tells the name of the file of this instance. While the application runs, nothing is edited in a galaxy, **Save Galaxy** is disabled, and a galaxy with changes is not left until the application is stopped; closing NebulaStudio meanwhile only writes it, if asked to, without reading its instances again;
- in the **Components** tab, the components of the loaded plugins, with a viewer of the selected one: what it is and its properties. The search bar above them, also reached with Ctrl+F, keeps those whose name holds what is typed, whatever its case: `lic` finds `maLicence`; next to it, **Description** or **Category** searches their descriptions or their categories instead. When the selected component is no longer listed, another one is selected, or none;
- on the left, the edition zone of the application: a component dragged from its list and dropped there is instantiated, named after its component and a number (`Greeter1`, `Greeter2`...), and shown where it was dropped. Its instances can be moved and selected. The interfaces of an instance are listed under its names, each with a dot on an edge: those it consumes on the left, a circle, two stacked for a list, with an asterisk after the name of those the component cannot do without; those it provides on the right, a disc while the interface is available and a dotted circle otherwise. Hovering a dot tells at once, in a tooltip, whether the interface is provided or consumed, its type, whether it is mandatory and its state; it does too while a link is being drawn. Dragging from the dot of a provided interface to the dot of a consumed one of the same type, or the other way round, binds them and draws a link between them, in place of the link the consumed one had; a list keeps its links, the new one coming after them. While the link is being drawn, the dots it cannot be bound to are dimmed. Right-clicking the dot of a consumed interface offers the same links in its context menu, under **Bind to**: the interfaces of its type the other instances of the edition zone provide, named after their instance (`Ticker1.display`), those it is bound to checked, as radio buttons for an interface bound to one at most, as check boxes for a list. Choosing one binds them, as dragging does; choosing a checked one removes their link. When no other instance provides its type, the menu says so.
- the dot of an interface is put on the other edge of its instance there, or on another row, to have its links go out where what it is bound to is: Shift+right-clicking it opens a menu of its own, which its tooltip tells. **Dot on the left edge** and **Dot on the right edge**, as radio buttons, the edge it is on checked, put it on that edge: its name follows it, inside the instance, and its links, the one being drawn from it included, go out of that edge; **Expose...** then adds the stargate on that side, its dot facing the interface. **Swap with** lists the other interfaces of the instance, from the top, each with its kind (`timer (consumed)`): choosing one swaps their rows, whatever their kinds, a provided interface going above a consumed one as well, each dot keeping its edge and its links following it; an interface the instance declares once rows were swapped comes last. The edge and the row of each dot are saved with the project, and kept while the interfaces of its instance are shown again, and when an interface of a stargate is renamed in place; they go with their interface when it is removed. While the application runs, a dot stays where it is.
- an instance that does not work, as an interface it cannot do without is bound to nothing, says so: an exclamation mark in an amber disc, in the top left corner of its names, and the dot and the name of that interface in amber. Its tooltip, and the one of the dot, tell what is missing and how to bind it. Binding the interface takes the marks away; removing what it was bound to, or their link, brings them back. A galaxy placed without what could not be restored of its file, or that holds such a galaxy, at any depth, is marked the same way, its tooltip telling what it misses, as it misses it now: once its file, or the one of the galaxy it holds, is mended and read again, the mark goes.
- an instance is renamed and colored there too. Double-clicking its names, or **Rename component** in its context menu, edits its name in place, until Enter is pressed or anything else is clicked; Escape gives the edition up. An instance keeps a name no other one has, the one a project and `Universe::component()` know it by: a name already taken is refused, which the status bar tells, and so is no name at all. **Change component color...**, in the same menu, colors its names, which tells it from the others at a glance: the color is chosen with its opacity, and lets the instance show through as much as it is translucent. **Reset component color** gives it back the colors of the style.
- an instance is removed there as well: **Remove component**, in its context menu, removes the one under the cursor from the application, and the Delete key removes the selected ones, all of them when several are; while a name is edited, the key is for what is typed. Its links go with it: what consumed its interfaces is no longer bound to anything. An instance is removed at once, without a question. A link is removed the same way, without its instances: clicking it selects it, drawn in the color of the selection, and the Delete key removes it, as **Remove link** does in its context menu; the interface it went into is no longer bound to anything, or, for a list, to what the link came from only. Hovering a link draws it thicker, and its tooltip tells what it binds: `Window1.content is bound to Ticker1.display`. Dragging a rectangle over the edition zone selects the instances in it, but not the links that cross it: the Delete key then removes those instances with their own links, and no other link.
- a link is anchored there as well, to have it go through points of the edition zone, around an instance, say: double-clicking it, or **Add anchor point** in its context menu, adds an anchor where it was clicked, a small diamond on its line, which it goes through wherever its instances are, in the style of the links, from its provided interface to each of its anchors in turn, then to its consumed interface, through each anchor the way from the point before it to the one after it: leftwards when the one after it is on the left; an anchor added between two others is gone through between them. Dragging an anchor moves it, without moving what is selected. Double-clicking an anchor, or **Remove anchor point** in its context menu, removes it; **Remove anchor points**, in the menu of the link, removes them all. The anchors of a link are saved with the project, and kept when its instances are shown again, as their interfaces change; they go with the link when it is removed. While the application runs, they are neither added, moved nor removed.
- a link branches off another one there, to bind several instances to the same provided interface without drawing a line from its dot to each: Shift+dragging from a link, or from one of its anchors, to the dot of an interface consumed that can be bound to the one the link comes from binds them, as dragging from that dot does, and their link goes through that point, a junction, a filled disc: up to it, the two links go through the same points, along one line, drawn once; from there on, each goes its own way. The tooltips of a link and of an anchor tell so. Dropped on nothing it can be bound to, or given up with Escape, it binds nothing; dropped on an interface already bound to the same provided interface, it has their link go through the junction, in place of its own anchors. A link branches off a branch as well, or off the line links share, which gives a tree of lines from one dot. Dragging a junction moves it, the links through it following; an anchor added on the line links share, by a double-click or **Add anchor point**, is one of each of them. Hovering the line links share draws each of them thicker, and its tooltip tells all they bind; clicking it selects them all, and the Delete key, or **Remove links** in its menu, removes them all, while clicking the line of one of them past the junction selects it alone. A link selected is drawn whole, over the others. When all the links through a junction but one are removed, it is an anchor of that one, which still goes through it. Double-clicking a junction, or **Remove junction point** in its menu, has each link through it go from its provided interface again, through its own anchors past it only: none is removed. The links through a junction are saved with it, the junction and the anchors before it written in the `anchors` of each, and go through it again once the project is opened, or as their instances are shown again. While the application runs, no link branches off another one, and a junction is neither moved nor removed.
- the edition zone is zoomed in and out, from a quarter of its size to four times it: the + and - keys zoom it around its middle, as do **Zoom In** (Ctrl++) and **Zoom Out** (Ctrl+-) in the **View** menu, and Ctrl with the mouse wheel around what is under the cursor; **Actual Size** (Ctrl+0) shows it at its own size again. While a name is edited, + and - are for what is typed. The status bar tells the zoom level. Dragging with the middle button held moves the edition zone, what was under the cursor following it: wherever it is pressed, on an instance as on the background, nothing is selected or moved, and a name being edited stays so. Zooming and moving only change what is seen, while the application is edited as while it runs, and in a galaxy opened as in the application: they are not saved with the project.
- the whole edition zone is seen at once in its overview, under the properties of the instance selected: the scene it shows, the application or the galaxy opened, small enough to be whole, without its grid, its area within an edge, and what the edition zone shows of it framed in the color of the selection, the frame following it as it is scrolled, zoomed or resized. Clicking the overview, or dragging in it, shows that part of the scene in the middle of the edition zone, whatever its zoom: nothing is selected, moved or edited from it, and it does not take the keys. **Overview**, at the end of the **View** menu, shows it or hides it, what is above it taking its room. NebulaStudio keeps that choice for the user who made it, and shows the overview at its next launch until it is hidden: it is in the file of its preferences, see its theme below. As the zoom does, it only changes what is seen, while the application runs too.
- the instances of the application are found from the field above the edition zone, on the right, which Ctrl+Shift+F, or **Find Instances** in the **View** menu, gives the keys to: whether a component is instantiated, and where, in the application or in a galaxy placed there, at any depth. As it is typed, it lists the instances whose name, or the name of whose component, holds what is typed, whatever its case, each with the name of its component: those of the application first, in the order of their names, then those of its galaxies, one galaxy down after the other, each named after the galaxies it is in: `greet` lists `Greeter1`, `Greeter2`, `Hello`, an instance of `Greeter` renamed, then `Clock1.Greeter1`, an instance in the galaxy `Clock1`. Choosing one, or pressing Enter, opens the galaxy it is in, when it is in one, leaving those opened that are not on the way to it as the path above the edition zone does, which asks to save one that changed; then it selects it alone, its properties shown on the right of the edition zone, and shows it in the middle of the edition zone. Pressing Enter again shows the next one found, the status bar telling which of them it is (`Greeter2 found, 2 of 4`), the first one again after the last; when none of them is selected, the first one shown is the first one of the galaxy opened, or of a galaxy it holds. An instance named what is typed, `Clock1.Greeter1` say, is found alone; otherwise, those whose own name it is, in galaxies: `Greeter1` finds `Clock1.Greeter1` and `Alarm1.Greeter1` when the application has no `Greeter1`. When none is found, the status bar says so. It searches while the application runs as well, though a galaxy that changed is not left then.
- the links are drawn as curves until another style is chosen in **View** > **Links**: **Curves** go out of the edge of the provider its dot is on, the right one unless it was put on the other, and into the edge of the consumer its dot is on, the left one unless it was put on the other, bending between them; **Straight Lines** go from one dot to the other; **Right Angles** go out and in as curves do, in horizontal and vertical lines, across halfway between the two instances, or back across halfway between their heights when the consumer is not far enough the way the link goes out of the provider, or around them when both dots face the same way. Every link has the style chosen, in the application as in a galaxy opened, and so does the link being drawn. As the zoom does, it only changes what is seen, while the application runs too: it is not saved with the project. NebulaStudio keeps it for the user who chose it, and draws the links in that style at its next launch, curves until another style is chosen: it is in the file of its preferences, see its theme below.
- in the edition zone too, colored zones that group instances, by what they are for, say: **Add zone**, in its context menu, adds one where it was right-clicked, under a title typed at once; the menu of an instance does not offer it. Dragging a zone by its title moves it with what is in it then: the instances whose center is in it, and the zones that are entirely in it. Dragging an edge or a corner resizes it. Double-clicking its title edits it, and right-clicking anywhere in a zone renames it, changes its color or removes it, which leaves what is in it. Between its title and its edges, a zone lets the mouse through: instances are selected there as anywhere else.
- in the edition zone as well, the settings files of the application, which keep the values its user gives some properties, the profile they chose, say, from one run to the next; the value the project gives such a property becomes its default value. **Add settings file**, in the context menu of the edition zone, adds one where it was right-clicked, a sheet titled with the name of its file, and opens its dialog at once. Its header shows the name typed and what the file is for; below it come the name of its file, `settings.json` unless another one is given, or `settings2.json`, `settings3.json`... when another file has that name, its directory, the configuration directory of the user unless another one is given, emptied by the button at its end, and where the file is written, then the properties it holds, checked among those of the instances, and of their objects, that a project saves, each with its default value. Checking an instance, or a group of objects, checks all its properties, and unchecking it unchecks them: it tells whether all, some or none of them are held. The field above them filters the properties by their name, or by the name of their instance or of their group, and **Held only** shows only those the file holds, whose number is told next to the title of the properties; when none is shown, a text tells why. A property is held by a single file: one another file holds is listed with the name of that file, and cannot be checked. Several instances can keep their properties in the same file, and an application can have several files, each of its own name: the dialog is not accepted with the name of another file, whatever its case and their directories, as the two would be written over each other, which it tells in amber, as it tells that a name is needed. Dashed lines join a file to the instances whose properties it holds, and its tooltip tells where it is written and what it holds. Double-clicking it, or **Edit settings file...** in its context menu, opens its dialog again; **View and edit file...** shows the text of the file, the values of the user under the names of the instances, as it is: what is typed there is written to the file as it is typed once the dialog is accepted, its directory created when needed, and **OK** is disabled while the text is not a JSON object, which it tells in amber with the line where the text stops being JSON. The dialog follows the file: what another program writes there, or the application while it runs, is shown at once, unless something was typed meanwhile, in which case it tells that **OK** writes over it. **Write default values** writes the values of the project to the file, in place of those of the user, to start trials over or to make the file to deliver; **Remove settings file**, or the Delete key, removes it. Removing an instance removes its properties from the files; renaming it keeps them, but the values its user gave it stay under its former name in the file. Selected alone, a settings file shows on the right of the edition zone, in place of the properties of an instance, the values its file holds, where the user of the application finds them: a row per property it holds, under the name of its instance, after the name of its object when it has one. A property the file holds no value for yet, or a value it cannot have, shows its default value in italics: the application writes it there when it starts. A value edited there is written to the file at once, its other content kept, and the file created when it does not exist yet; a value it cannot hold is told in the status bar. Above them come where the file is, and whether it does not exist yet, or cannot be read, in which case they are not edited. They follow the file, as the dialog does: a value written there by another program, or by the application while it runs, is shown at once. While the application runs, they are only shown.
- in the edition zone as well, the stargates of the project, which tell what the galaxy its file is has once placed in another one: the interfaces and the properties of its instances they expose. **Add stargate**, in the context menu of the edition zone, adds one, `Stargate1`, `Stargate2`..., the icon of the Stargate before "Stargate", and opens its dialog at once. Its header shows the name of the stargate and what it is for, and, in a galaxy opened, the name of that galaxy; below it, under each instance, its interfaces, then its properties, those a project saves, and those a galaxy among them exposes, which it exposes again, to check with a click on their box, each exposed under the name next to it, the one of the interface or of the property, followed by a number when another one has it, until another one is typed: double-clicking a row checks it and edits that name. Checking an instance, or a group of objects, checks all it has to expose, each under its name, and unchecking it unchecks them: it tells whether all, some or none of it is exposed. The field above them filters the interfaces and the properties by their name, or by the name of their instance or of their group, and **Exposed only** shows only what the stargate exposes, whose number is told next to their title; when none is shown, a text tells why. What another stargate exposes is listed with its name and the icon of the Stargate, and cannot be checked; a name that cannot be given, none or the one of another, is told in amber, and the dialog is not accepted with it. Its interfaces are those it exposes, the other way round, on the edges of its item: on the left those the galaxy provides, which the stargate consumes from one of its instances, on the right those the galaxy consumes, which the stargate provides to those of its instances that consume it, the same pointer to each of those checked under the same name; they are bound and linked as those of any instance, and the left ones are mandatory: a stargate whose interface is bound to nothing does not work. Its properties are listed under them, with where they are (`Greeter1.recipient`), dashed lines joining it to their instances. A project can have several stargates; what one exposes, another cannot, and two of them do not expose an interface the same way under the same name, nor a property. **Expose...**, in the menu of the dot of an interface of an instance, adds a stargate next to it that exposes that interface, bound to it, and edits the name it exposes it as at once; double-clicking the name of an interface of a stargate renames it, its links kept. Double-clicking a stargate below its name, or **Edit stargate...** in its context menu, opens its dialog again, which also lists what it exposes that is bound to no instance any longer, to keep or not; a stargate is renamed, colored and removed as an instance is, with what it exposes. In the property editor, a property a stargate exposes has the icon of the Stargate, and its tooltip tells the stargate and the name it is exposed as.
- on the right of the edition zone, under the tabs, the editable properties of the instance selected in it, with their values: those that can be written and whose type has an editor (texts, numbers, booleans, dates and times, enumerations and flags, colors, URLs). An enumeration (`Q_ENUM`) shows the name of its value, chosen in the list of its values; flags (`Q_FLAG`) show the names of those they have, joined by `|`, checked in the list of their values, nothing when they have none; a color shows a swatch of it and its name, `#rrggbb`, or `#aarrggbb` when it is not opaque, nothing when it is not valid, and is chosen in a color dialog, opacity included, opened by a double-click on it, or by F2 or Space; a URL shows its text, typed there, an absolute path being the one of a local file, or chosen with the button in its field, which opens a dialog to choose a local file. A value chosen in a list or a dialog is written at once. They are edited there and follow the changes the component notifies; the others are only listed in the viewer of the component. The properties of the objects the component added with `addPropertiesForQObject()` are edited there as well, after its own, those of a named object in a group under its name: selecting a `Ticker` shows its `interval`, then the properties of its display under **Display**. They follow the objects the component adds or destroys, as a property is edited: the groups of the labels of a `LabelsComponent` come and go with its `count`, and so do the interfaces on its item, the links of those it removes with them. The name of a property a settings file holds is in italics: its value is the default one, and selecting the file shows the one its user keeps, see above. While the application runs, they are only shown.
- under the edition zone, the problems of the application: a row for each interface an instance cannot do without and that is bound to nothing, with the instance, the interface and its type, and how to fix it: drag from its dot to the dot of an interface of its type another instance provides, named there (`Ticker1.display`), or, when none does, add a component that provides one first. Then a row for each thing a galaxy of the application misses of its file, or of the files of the galaxies it holds, told in that galaxy (`In Clock1: Ticker1 is missing: ...`), and how to fix it: make it known, a plugin say, and open the project again, or open the galaxy to mend it, and save it. Double-clicking a row, or pressing Enter on it, selects its instance in the edition zone and shows it. The list follows the instances, their names and their links as they change, and what the galaxies miss; a sentence tells when every instance has what it needs, and every galaxy what its file holds.
- in its **Edit** menu, **Undo** (Ctrl+Z, ⌘+Z on macOS) undoes the last edit, one step at a time, and **Redo** (Ctrl+Shift+Z, ⌘+Shift+Z on macOS, also Ctrl+Y under Windows) does again the last one undone. Every edit is a step: an instance dropped, moved, renamed, recolored or removed, instances cut, pasted or duplicated, a link drawn, bound from **Bind to** or removed, an anchor or a junction added, moved or removed, the edge or the row of a dot changed, a zone added, moved, resized, renamed, recolored or removed, a settings file or a stargate added, edited in its dialog or removed, an interface exposed or renamed, a property edited, and the description of the application. A drag is one step, from the press of the button to its release, whatever it moved; so is what an entry of a context menu, the Delete key or a dialog does: removing an instance removes its links with it, and one **Undo** gives them all back. Undoing a step gives back exactly what was there before, the same names, properties, links, anchors and positions, and doing it again exactly what was there after; the status bar tells which (`Undone: Move Greeter1`). Once something else is edited, what was undone can no longer be done again. The steps of the application and of the galaxies opened are in one history, the last one done undone first, wherever it was done: a galaxy changes in its instance, which then differs from its file and asks to be saved when it is left, and the steps of a galaxy are no longer kept once it is left. **New**, **Open...** and unloading a plugin forget them all, as does closing NebulaStudio. While a name or a field is being typed, Ctrl+Z undoes what is typed there, not an edit. Nothing is undone while the application runs, nor while a link is drawn or something is dragged. The values a settings file holds, in its inspector or its text, the theme, the style of the links, the zoom and the overview are not edits of the application: they are not undone. The history is the `HistoryComponent` of its galaxy, see The history above, which keeps 100 steps;
- in its **Edit** menu too, **Copy** (Ctrl+C) copies the instances selected in the edition zone, components and galaxies placed, with what they are made of: their properties and those of their objects, the values a galaxy exposes, their colors, the edges and the rows of their dots, where they are, and the links between them, with their anchors and their junctions; a link to an instance that is not copied is not. A stargate is not copied, what it exposes being unique in its galaxy, nor are settings files and zones: a settings file holds a property once. **Paste** (Ctrl+V) places what was copied in what the edition zone shows, the application or a galaxy opened, two steps of the grid further right and down, then two more at each paste of the same instances in a row, for them not to cover one another: each keeps its name, unless another instance has it there, in which case it is named after it with the number after its own, `Counter3` for `Counter2`, `Display2` for `Display`, or the first one after it that no other instance has. The links between them are drawn again, and the instances pasted are selected alone; none of their properties is held by a settings file. Their plugins are found by their id among those NebulaStudio lists, and loaded, as those of a galaxy are: when one is unknown, or a galaxy pasted would hold the one it is pasted in, directly or not, nothing is pasted, which the status bar tells. **Cut** (Ctrl+X) copies the instances selected, then removes what is selected, as the Delete key does, and **Duplicate** (Ctrl+D) pastes a copy of them at once, without changing what was copied. The context menu of an instance offers **Cut**, **Copy** and **Duplicate**, which act on all the instances selected when it is one of them, on it alone otherwise, and the one of the edition zone **Paste**, which places the instances copied there, the top left corner of what they cover where it was opened. What is copied is in the clipboard of the system: another window of NebulaStudio pastes it as well. **Cut**, **Copy** and **Duplicate** are disabled while no instance is selected, **Paste** while nothing was copied, and all of them while the application runs; while a name or a field is being typed, Ctrl+C, Ctrl+X and Ctrl+V are for what is typed. Each of them is a step of the history: one **Undo** takes back what was pasted, or gives back what was cut;
- in its **Run** menu, **Start** (F5) and **Stop** (Shift+F5): the application assembled in the edition zone runs there as it does on its own, see Running an Application below. A triangle in the corner of each instance tells that it runs. The application has two modes, as its instances do: it is edited, then it runs, and it is not edited while it runs. Until it is stopped, its instances can be selected, and their properties read beside the edition zone, but nothing is dropped, moved, linked, renamed, recolored, added or removed in the edition zone, nor any property edited: its context menu and the Delete key only tell, in the status bar, that the application has to be stopped first. **New** and **Open...** are disabled meanwhile, as is **Start**; a refusal to start is told in a message box, and the application is edited again. While it runs, its properties change, from the values of the user its settings files give them, or from what its components do, and what changes those the files hold is written to them; **Stop** gives every property the value it had when it started, the one of the edition, and the project is saved with these values, even while it runs: running it does not change it. The status bar tells when a file cannot be read or written.

`WidgetsPlugin`, listed from the start, makes the main window of an application from its components, each of which creates its own widgets. A `MainWindowComponent` provides its window as `mainWindow`, shown while the application runs at its `width` and `height`, under its `title`, and shows in its middle the widget it consumes as `centralWidget`. A `TopBarComponent` cannot do without a `mainWindow`: it is the bar at the top of that window, showing the actions it consumes as the list `actions`, then the widgets of the list `widgets`, each in the order of its binding; it has a `title`, its name in the context menu of the window, and is `movable` or not. An `ActionComponent` provides an `action`, with its `text` and its `shortcut` (`Ctrl+N`), and a `CounterComponent`, which cannot do without an `action`, counts the times it is triggered while the application runs, and provides a `display` of its `count`, written as its `text` tells, `%1` standing for the count. Bind the `action` to the `actions` of the bar and to the counter, its `display` to the `centralWidget`, and **Start**: each click on the action in the bar adds one to the count in the window. A `LabelsComponent` provides as many labels as its `count`, one at first and ten at most, as `label1`, `label2`..., each a widget whose `text` is edited in the group of its name: setting its `count` adds the next ones, or removes the last ones with their links. Bound to the `widgets` of the bar, they show in it.

`ExternalPlugin`, opened with **Open plugin...** from `<build>/external-plugins` (`<build>/external-plugins/<config>` with Visual Studio), or listed from the start with `NebulaStudio --plugin-dir <that directory>`, has a pair to bind: the `display` a `Ticker` provides and the `content` a `Window` consumes, which it shows in a window. Its `ProfileSelector` provides a `display` too, the list of its `profiles` in which the user chooses its `profile`: once a settings file holds that `profile`, the application shows the one chosen the next time it runs.

It is built in `<build>/bin` (`<build>/bin/<config>` with Visual Studio), next to the plugins.

Its theme is the one of Nebula, space: the night sky and the violets, blues and pinks of a nebula. It is dark or light as the system is, and changes with it while NebulaStudio is open; it is dark when the system does not tell. **View** > **Theme** chooses it: **System**, checked until another one is chosen, follows the system so; **Light** and **Dark** keep NebulaStudio light or dark whatever the system is, and the title bars of its windows too where the system lets an application choose. NebulaStudio takes it at once, and keeps it for the user who chose it: it starts in it, its splash screen too, until another one is chosen. It keeps it, with the style of the links and whether the overview is shown, in the JSON file of its preferences, `FabienDG/NebulaStudio.json` in the configuration directory of the user, `%APPDATA%` under Windows: `{"appearance": {"colorScheme": "dark"}, "edition": {"linkStyle": "rightAngles", "overview": false}}`, `system`, `light` or `dark` for the theme, `curves`, `straightLines` or `rightAngles` for the links, `false` while the overview is hidden; a value it does not know is the one by default, a file it cannot read is written again with what is chosen, and what else the file holds is kept. The names in the edition zone, the titles of the groups of properties, of the dialogs of a settings file and of a stargate and of their instances, and the name on the splash screen are written in [Space Grotesk](https://github.com/floriankarsten/space-grotesk), the rest in the font of the system. Each text and its background, and the edges of what can be used, the check boxes and the fields among them, meet the contrasts of WCAG 2.1 level AA: 4.5 to 1 for a text, 3 to 1 for an edge; so does the title of a zone, written in black or white, whichever contrasts more with its color, and the name of an instance given a color. The zones are added in the colors of the theme, in turn. What has to be fixed, an instance that does not work, is shown in amber, which meets the contrasts of a text over the instances, and is told without color too, by a mark. Its colors are defined once for each scheme, in `NebulaStudio/src/Theme.cpp`, and every window and item takes its own from them.

NebulaStudio is displayed in English or in French. It starts in the language of its preferences, else in the first language of the system it has, else in English. **View** > **Language** chooses it: **System**, checked until another one is chosen, follows the system; **English** and **Français** keep that language whatever the system is. The choice applies the next time NebulaStudio starts, and the status bar says so. It is kept in the same file, as `{"appearance": {"language": "fr"}}`, `system` or the code of a language. When a language is not available, NebulaStudio says which one it could not use, which one it is displayed in, and why: in a box when it is the language of the preferences, which stays as it is written, in the status bar when it is the language of the system, and in its log in both cases. Its standard dialogs follow, except those the system draws, such as the file dialogs under Windows. The messages of Core, of `NebulaApplication` and of the plugins, and `--help`, stay in English.

The logo of Nebula, a nebula crossed by three astres bound to one another, is on its splash screen, it is the icon of its windows and of their buttons on the taskbar, and, on Windows, the one of `NebulaStudio.exe` in the file explorer and where it is pinned. It is drawn in `NebulaStudio/resources/nebula.svg`. Each term of the [glossary](docs/glossary.md) has its icon as well, drawn in `NebulaStudio/resources/icons/` in the colors of the theme, which read over its dark scheme as over its light one: the Univers on **New**, the Galaxy on the **Galaxies** tab, beside each galaxy of its list, on the galaxies placed in the edition zone, on **Open galaxy**, on the path to a galaxy shown, on **Description...** and on **Add zone**, the Astre beside each component of their list, the Comet on **Add settings file**, **Edit settings file...** and the dialogs of a settings file and of its text, and the Stargate on **Add stargate**, **Expose...**, **Edit stargate...**, the stargates of the edition zone, their dialog, and the properties they expose in the property editor.

### NebulaStudio, a galaxy

NebulaStudio is a galaxy as well: `StudioPlugin/NebulaStudio.nbp` assembles its window from the components of `StudioPlugin`, in `StudioPlugin/`, each a part of NebulaStudio made of its own classes, bound to one another as the window of NebulaStudio binds them. The galaxy is copied to `scene/` next to the applications by each build, `<build>/bin/scene` (`<build>/bin/<config>/scene` with Visual Studio): `NebulaStudio.exe` runs it, NebulaStudio lists it in its **Galaxies** tab, opens it to show how its parts are bound, and runs it with **Start**, which shows a NebulaStudio of its own; `ExampleUniverseApp scene/NebulaStudio.nbp`, from `<build>/bin`, runs it as well, until its window is closed. The copy is given the content of the one of `StudioPlugin/` again by each build: that one is the galaxy to edit. What is saved to the copy is the NebulaStudio that runs next, until the next build.

| Component | What it is |
| --- | --- |
| `StudioComponent` | What the parts share, provided as `studio`: the application they assemble, with the plugins of `plugins/` next to the application that runs it and of the directories its command line gives with `--plugin-dir`, the preferences of the user of NebulaStudio, the style of the links, the theme and the language say, and what the parts tell one another. The first one gives the application that runs it the language of NebulaStudio and its theme, light, dark or as the system is, as its user chose it last; the theme chosen in **View** > **Theme** of any of them is the one of the application from then on. Stopping it stops the application it assembles |
| `EditionZoneComponent` | The edition zone, as `widget` and as `zone`, with its **Edit** menu, `editMenu`, its **View** menu, `viewMenu`, its **Run** menu, `runMenu`, and the label of its zoom level, `zoomLabel`. What is edited there is kept in the `history` it consumes, a `Nebula::IHistory`: the `HistoryComponent` of `StandardPlugin`, `History` in the galaxy; without one, nothing is undone |
| `ProjectComponent` | The project file of the application, as `project`, with its **File** menu, `fileMenu`; it needs the `zone` the application is shown in. Each time it starts, it opens its `file`, when it has one, once the changes of the application are saved or given up: `NebulaStudio my.nbp` gives it `my.nbp` |
| `PluginListComponent` | The plugins, as `widget`: unloading one removes its instances from the `zone`, when it has one |
| `GalaxyListComponent` | The galaxies of its `directory`, as `widget`: `scene/` next to the application that runs it while it is empty, a relative one read from the directory of that application; one is opened by the `project`, when it has one. A directory chosen in the list while it runs is its `directory` until it is stopped, which a settings file can keep |
| `ComponentListComponent` | The components of the loaded plugins, as `widget` |
| `PropertyEditorComponent` | The editor of the properties of the instance selected in the `zone`, as `widget` |
| `ProblemListComponent` | What keeps the instances from working, as `widget`: activating a row shows its instance in the `zone`, when it has one |
| `OverviewComponent` | The overview of the scene the `zone` shows, as `widget`, for as long as it has the `zone`. **Overview**, its entry at the end of the `viewMenu`, shows it or hides it, which the `studio`, when it has one, keeps for the user of NebulaStudio |
| `StudioWindowComponent` | The main window, shown while it runs, at its `width` and `height`: the `centralWidget` in its middle, the `menus` in its menu bar and the `statusWidgets` on the right of its status bar, in the order of their bindings. It is titled after the `project`, which saves its changes or gives them up before it closes, and its status bar tells what the `studio` tells |
| `SplitterComponent` | Its `widgets` side by side, or one above the other when it is `vertical`, at their `sizes` (`1080, 360`), the one it has `stretched`, from 0, taking the room it gains. `hiddenWhileDragging`, it is hidden while what is dragged from the lists of its widgets is out of it, until it is dropped, what it is beside taking its room: the right side of NebulaStudio, its lists, its property editor and its overview |
| `TabsComponent` | Its `pages` in tabs, each under its window title, beside its window icon when it has one: the lists of NebulaStudio name themselves, **Components**, **Galaxies** and **Plugins**. The first one bound is shown at first. `hiddenWhileDragging`, as a `SplitterComponent` |
| `GroupComponent` | Its `content` under a `title`, in a frame |

Each part is built once it has the `studio`, and destroyed as it loses it, those it was provided to giving it back first: removing the `StudioComponent` empties the window, and a new one bound to the parts fills it again. Bound otherwise, they make another NebulaStudio, its components on the left and its plugins on the right, say, without a line of code. NebulaStudio lists `StudioPlugin` as loaded, by the application that runs its galaxy, which its **Unload** refuses, and its components among the others, which share their list: dropped in its edition zone, they make one more NebulaStudio.

---

## 📁 Project File

NebulaStudio saves what is in its edition zone to a `.nbp` (Nebula Project) file, and opens it again, from its **File** menu: **New**, **Open...**, **Save** and **Save As...**. Unless another directory is chosen, the projects are saved to, and looked for in, `scene/` next to NebulaStudio, created the first time one is saved: `<build>/bin/scene` (`<build>/bin/<config>/scene` with Visual Studio). A project that has a file is saved and looked for next to it instead. A project file given on its command line is opened as soon as its main window shows: `NebulaStudio my.nbp`. Before the application is replaced, or NebulaStudio closed, it asks whether to save it when it changed since it was saved or opened.

A project file is a galaxy, named after its file: `Clock` for `Clock.nbp`. **Description...**, in the **File** menu, asks for its description, a few words on what it is for, saved with it and shown with it in the **Galaxies** tab; **New** starts without one.

A project file is a JSON object:

```json
{
    "version": 1,
    "description": "Shows the time in a window",
    "plugins": [
        { "id": "FabienDG.Nebula.ExternalPlugin", "file": "../../external-plugins/Debug/ExternalPlugin.nbdl" }
    ],
    "components": [
        {
            "name": "Ticker1",
            "type": "FabienDG.Nebula.ExternalPlugin.Ticker",
            "x": 200,
            "y": 120,
            "color": "#804e79a7",
            "properties": { "interval": 250 },
            "objects": [
                { "name": "Display", "properties": { "digitCount": 8, "windowTitle": "Clock" } }
            ]
        },
        { "name": "Window1", "type": "FabienDG.Nebula.ExternalPlugin.Window", "x": 500, "y": 160,
          "sides": { "consumed": { "content": "right" } }, "properties": {} },
        { "name": "Hello1", "type": "Nebula.Galaxy", "galaxy": "galaxies/Hello.nbp", "x": 200, "y": 520,
          "properties": { "name": "Nebula" } }
    ],
    "bindings": [
        { "consumer": "Window1", "consumed": "content", "provider": "Ticker1", "provided": "display",
          "anchors": [ { "x": 420, "y": 320 } ] }
    ],
    "settings": [
        {
            "file": "user.json",
            "directory": "",
            "x": 200,
            "y": 360,
            "entries": [
                { "component": "Ticker1", "property": "interval" },
                { "component": "Ticker1", "object": "Display", "property": "digitCount" }
            ]
        }
    ],
    "zones": [
        { "title": "Display", "color": "#59a14f", "x": 100, "y": 60, "width": 560, "height": 240 }
    ]
}
```

| Key          | Value                                                                                                   |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| `version`    | `1`: a file of another version is not opened                                                            |
| `description` | What the galaxy the file is, is for, written when it has one                                           |
| `plugins`    | The plugins of its components, loaded when it is opened; `file` is where a plugin is looked for when it is not found by its `id`, as those of `plugins/` are, relative to the plugin root |
| `components` | The instances: their name, the id of their component, where they are in the edition zone, their color when they were given one, the `sides` of the dots of their interfaces put on the other edge and their `rows` once swapped, their properties and those of their objects; for a galaxy, of type `Nebula.Galaxy`, its `galaxy` file and the values of the properties it exposes instead; for a stargate, of type `Nebula.Stargate`, what it exposes |
| `bindings`   | What a component consumes (`consumer`, `consumed`) bound to what another provides (`provider`, `provided`); a list has one for each of its bindings, in its order; the `anchors` of its link, the points it goes through in their order, when it has some: the links of a same provided interface whose anchors start with the same points go through them together, along one line, up to the junction where they part |
| `settings`   | Its settings files, written when it has some: the name of the `file`, its `directory`, where it is in the edition zone, and its `entries`, the properties it holds |
| `zones`      | The colored zones of the edition zone                                                                   |

`x`, `y`, `color`, `sides`, `rows`, `anchors` and `zones` are only for NebulaStudio: an application runs without them. The `color` of a component is written `#aarrggbb`, its opacity first: `#804e79a7` is half translucent; `#rrggbb` is read too, as an opaque color. The `sides` of a component tell, under `consumed` and `provided`, by the name of the interface, the edge its dot is on, `left` or `right`, when it is not the one of its kind: the left edge for a consumed interface, the right one for a provided one; they are written only when there is one. The `rows` of a component list its interfaces from the top, each by its kind and its name, `[ { "provided": "display" }, { "consumed": "content" } ]`, when they are not in the order of their kinds, those it consumes then those it provides; an interface they do not list comes after the others.

An entry of a settings file is a property of a `component`, or of one of its objects, given by the `object` name it was added with and, when it is not the first object of the component added with that name, its `index` among them, from 0. The `file` of each is its own: a second file of the same name, whatever its case, is reported when the project is opened, and keeps the name it was given then. The `directory` of the file is the configuration directory of the user when it is empty, `QStandardPaths::AppConfigLocation` of the application that runs (under `%LOCALAPPDATA%` on Windows), and is read from the directory of the application when it is relative. The file holds the values of the user under the names of the components, as a project holds them:

```json
{
    "Ticker1": {
        "properties": { "interval": 250 },
        "objects": [ { "name": "Display", "properties": { "digitCount": 8 } } ]
    }
}
```

What else the file holds is kept, so that applications can share one. Run from NebulaStudio, an application writes its files with an empty directory to the one of NebulaStudio, not to the one of the application delivered: what is tried in NebulaStudio does not change what its users have.

A galaxy placed in the project, of type `Nebula.Galaxy`, is held by its file only: the `galaxy` file, relative to the directory of the project, for both to be moved together, or whole when the project has no file yet or the galaxy is on another drive. Its components, their links, their values and its settings files are those of that file, read again each time the project is opened, and each time NebulaStudio saves the galaxy from one of its instances; a galaxy it holds is read the same way, relative to its own file. Saved from an instance, the file of a galaxy is written as a project is, its galaxies relative to it and its settings files under the names it gives them, without the names of the galaxies they are in. The `plugins` of the project are those of its components and of the components of its galaxies. A galaxy that cannot be placed any longer, its file gone or unreadable, is reported as missing; one a plugin it needs is unknown to, or cannot be loaded for, is placed without the components of that plugin, and what its file misses is reported after the rest, under its name: `In Hello1: The plugin ... is not loaded: ...`.

What a galaxy has once placed is what the stargates of its file expose. A stargate, of type `Nebula.Stargate`, lists the interfaces the galaxy `provided`, each of which the stargate consumes from one of its components, the interfaces the galaxy `consumed`, which the stargate provides to its components, each with its `name` and the `type` of its pointer, and the properties it `exposed`, each under its `name`, given as an entry of a settings file is, by its `component`, its `object` and its `index` when it is of one, and its `property`. Its interfaces are bound in the `bindings` of its file, as those of any component, under their names. Each list is written when it is not empty:

```json
{
    "name": "Stargate1",
    "type": "Nebula.Stargate",
    "provided": [ { "name": "greeter", "type": "IGreeter*" } ],
    "consumed": [ { "name": "screen", "type": "QWidget*" } ],
    "exposed": [ { "name": "name", "component": "Greeter1", "property": "recipient" } ]
}
```

The project that places the galaxy binds its interfaces under those names, and holds, in the `properties` of the galaxy, the values of the properties it exposes, by the names they are exposed as, the ones of the edition while the application runs: each instance has its own, and the others are those of the file. A galaxy that exposes no property is written without them. What a stargate cannot expose any longer, a component gone, a type no component has, a name another stargate exposes the same way, is reported when the file is read, and so is a value a galaxy cannot be given.

A plugin of a project is looked for by its `id` first, among the plugins of `plugins/` and of the `--plugin-dir` directories, and loaded when it is not yet; its `file` is only looked at when none of them has that `id`. A project opens wherever its plugins are, then, given their directory.

The plugin root is the directory of NebulaStudio unless another one is given on its command line: `NebulaStudio --plugin-root <directory> my.nbp`; it is the directory of the application that runs a project unless `--plugin-root` or `Universe::setPluginRoot()` sets it. The files of the plugins are written relative to it, so that a project is opened again wherever NebulaStudio and its plugins are moved to together, or wherever the plugins alone are, given their root. A file on another drive than the root cannot be relative to it and is written whole; a file written whole is read as it is.

The `properties` of a component are those that can be written and whose value JSON holds as it is: numbers, booleans and texts, and whatever is read back from its text, as dates, colors and URLs are. An enumeration (`Q_ENUM`) is held by the name of its value, `"mode": "Fast"`, flags (`Q_FLAG`) by the names of those they have joined by `|`, `"style": "Bold|Italic"`, an empty text when they have none, unless one of their values is 0 and names it, a color by its name, `#rrggbb`, or `#aarrggbb` when it is not opaque, its opacity first, as the `color` of a component, and a URL by its text, `"https://example.com/a%20b"`. A value that would not be read back as it is, is not written, nor held by a settings file: a null date, a color that is not valid, or whose channels do not fit in 8 bits each, as one given in floating-point numbers can (QColorDialog only gives those that fit). Flags are declared with `Q_FLAG` alone: when their enumeration is declared with `Q_ENUM` too, Qt names their values as that enumeration's, and a value made of several is not written. JSON holds them by name, but they are given back in the order the component declares them, before those of its objects and before the bindings, and those of a galaxy in the order it exposes them: a property that tells what a component has, its `count` of labels say, gives it what the rest of the project sets and binds.

Its `objects`, written when it has some, are those it added with `addPropertiesForQObject()`, in the order it added them: the `name` each was added with, empty when it has none, and its `properties`, chosen as those of the component are. When the project is opened, each is given to the first object of that name not given one yet; an object the component no longer has is reported as missing.

Opening a project tells what could not be restored, a plugin that is no longer where it was, say, and opens the rest: a component no loaded plugin provides is left out, with its links, as are a link whose interface is gone, a property that does not take its value, and a galaxy whose file cannot be read; a galaxy placed in it is opened the same way, without the components of a plugin it needs that is unknown or cannot be loaded. The file is then no longer the one **Save** writes to, which would write over what is missing.

---

## ▶️ Running an Application

A project is an application: a galaxy, whose components run. `Nebula::NebulaApplication`, of the `Nebula::Application` library, is the `QApplication` of an executable whose content is a galaxy: it loads it as it is built, and runs it with `exec()`. This is all the `main` of an application has to do:

```cpp
#include "Nebula/Application/NebulaApplication.h"

int main(int argc, char* argv[])
{
    Nebula::NebulaApplication app(argc, argv, QStringLiteral("Clock.nbp"));
    return app.exec();
}
```

Built, it gives `QCoreApplication` what the executable tells of itself, reads its command line, writes the messages as it is asked to, lists the plugins of `plugins/` next to the executable and of the directories it is given, then opens the galaxy, the name of its file or its path, looked for in `scene/` next to the executable unless other directories are given: its plugins are loaded, its components instantiated, set and bound, as `Universe::open()` does below. `exec()` starts it, processes the events until the application quits, once its last window is closed say, stops it, which has its settings files written, and returns the code the application quit with. When the galaxy cannot be found or loaded, all of it, `exec()` returns `NebulaApplication::LoadFailed` at once, and `StartFailed` when one of its components refuses to start: why is logged as a critical message, told by `errorString()` and by the signal `failed()`, and shown in a box when `failureBox` asks for one. `isLoaded()`, `galaxyFile()` and `universe()`, the `Nebula::Universe` it runs, tell the rest: `app.universe().component(QStringLiteral("Clock1"))` reaches one of its components, before `exec()` say. There is one at a time, as there is one `QApplication`.

Its options are given by the code, a `Nebula::ApplicationOptions`, and by the command line, which it processes itself: `--help` and `--version` are among its options, and an option nobody declared is refused. `commandLine = false` leaves the command line to a `main` that reads it all by itself.

| Option | On the command line | What it is |
| --- | --- | --- |
| `pluginDirectories` | `--plugin-dir <directory>`, as many times as needed | Directories of plugins, scanned after `plugins/` next to the executable, those of the code first: a plugin found again is skipped, and a directory that does not exist is skipped with a warning |
| `pluginRoot` | `--plugin-root <directory>`, which replaces it | The directory the files of the plugins are relative to in a project file: the directory of the executable when it is empty |
| `galaxyDirectories` | `--galaxy-dir <directory>`, as many times as needed | Where the galaxy is looked for, those of the command line first: the first one that has it is the one. `scene` until it is given others |
| `executable` | | What the executable tells of itself, given to `QCoreApplication`: its `name`, its `version`, which `--version` shows, its `organization`, part of the directory settings files are written to by default, and its `organizationDomain`. Then its `description`, which `--help` shows, and its `icon`, the file of the icon of its windows, a resource say. Those left empty stay as Qt has them |
| `commandLine` | | Whether the command line is read: `true` until it is told otherwise |
| `arguments` | `[name]`, in their order | The arguments of the command line, each one given to a property of an instance of the galaxy once it is loaded, see below |
| `logLevel` | `--log-level <level>`, `debug`, `info`, `warning`, `critical` or `fatal`, which replaces it | The least severe messages written: `QtDebugMsg`, all those Qt writes, until it is given another one. The rules of `QT_LOGGING_RULES` take precedence over it, and an unknown level is refused as a galaxy not found is. A running [log](#the-log) of the galaxy disables more of them, never fewer |
| `console` | `--console` | Whether the messages are written to the error output, rather than where Qt writes them: an application without a console of its own on Windows writes them to the console of the terminal it is started from |
| `logFile` | `--log-file <file>`, which replaces it | A file the messages are added to as well, its directory created: one that cannot be opened is refused |
| `logger` | | A function the messages are given to as well, as a `QtMessageHandler` is, one at a time, in the thread that logs them, to show them in a window, say: one it logs itself is written by Qt to the error output, not given to it again |
| `failureBox` | | Whether `exec()` tells in a box why the galaxy does not run, for an application with windows, whose messages nobody reads: `false` until it is asked for |

A relative directory or file is read from the directory of the executable in the code, and from the current directory on the command line. Once the application is destroyed, Qt writes the messages as it did before.

```cpp
#include "Clock_info.h" // Generated by CMakeUtils for the executable Clock

Nebula::NebulaApplication app(argc, argv, QStringLiteral("Clock.nbp"),
                              {.pluginDirectories = {QStringLiteral("extensions")},
                               .executable = {.name = QString::fromUtf8(ClockInfo::name),
                                              .version = QString::fromUtf8(ClockInfo::version)},
                               .logLevel = QtInfoMsg,
                               .failureBox = true});
```

An argument of the command line is a `Nebula::CommandLineArgument`: its `name` and its `description`, which `--help` shows, and the `instance` of the galaxy, by its name, whose `property` it is given to, converted to the type of that property, once the galaxy is loaded and before it starts. `path` tells it is a file or a directory, given absolute then, read from the current directory. None has to be given, and the first one given is the first one declared. One that cannot be given, to an instance the galaxy does not have or a property that does not take it, is refused as a galaxy that cannot be loaded is. `Viewer picture.png` has the instance `Picture1` show that file:

```cpp
Nebula::NebulaApplication app(argc, argv, QStringLiteral("Viewer.nbp"),
                              {.arguments = {{.name = QStringLiteral("picture"),
                                              .description = QStringLiteral("Picture to show."),
                                              .instance = QStringLiteral("Picture1"),
                                              .property = QStringLiteral("file"),
                                              .path = true}}});
```

A `main` that has options of its own declares them in a `QCommandLineParser` and gives it to the application, before the galaxy: the application adds its options and its arguments after them, then processes the command line, whose options the `main` reads from the same parser afterwards.

```cpp
QCommandLineParser parser;
parser.addOption({QStringLiteral("city"), QStringLiteral("City whose time is shown."), QStringLiteral("name")});
Nebula::NebulaApplication app(argc, argv, parser, QStringLiteral("Clock.nbp"));
const QString city = parser.value(QStringLiteral("city"));
```

It links to `Nebula::Application`, which links to `Nebula::Core` and Qt Widgets: outside Nebula, `find_package(Nebula 3.0 REQUIRED COMPONENTS Application)` defines both. The plugins of the galaxy are loaded as it is opened, found by their id among those listed, or from the file the project gives them, relative to the plugin root.

### The Universe of an application

`Nebula::Universe` is what a `NebulaApplication` loads its galaxy in, and what NebulaStudio assembles in its edition zone: an application can use it on its own, with its own `QApplication`. `Universe` instantiates the components of a project as it defines them and runs them:

```cpp
#include <QApplication>

#include "Nebula/Application/Universe.h"

int main(int argc, char* argv[])
{
    QApplication app(argc, argv); // A QCoreApplication is enough when no component shows a widget

    Nebula::Universe application;
    if(!application.open(QStringLiteral("scene/my.nbp")) || !application.start())
    {
        qCritical().noquote() << application.errorString();
        return 1;
    }
    return QApplication::exec(); // The application is stopped when it is destroyed
}
```

It links to `Nebula::Core` only: the plugins of the project are loaded when it is opened, from `plugins/` next to the application or from the file the project gives, relative to the plugin root.

Its command line can take the options NebulaStudio takes, `--plugin-dir <directory>`, as many times as needed, and `--plugin-root <directory>`: `Universe::addCommandLineOptions()` adds them to a `QCommandLineParser`, and `applyCommandLine()`, before the project is opened, scans the directories and sets the root.

```cpp
QCommandLineParser parser;
parser.addHelpOption();
Nebula::Universe::addCommandLineOptions(parser);
parser.addPositionalArgument(QStringLiteral("project"), QStringLiteral("Project file to run."));
parser.process(app);

Nebula::Universe application;
application.applyCommandLine(parser); // Before open(): the plugins of the project are found in those directories too
```

| Function                | What it does                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------------- |
| `open(filePath)`        | Loads the plugins of the project, instantiates its components, sets their properties, binds their interfaces and reads its settings files. `false`, with `errorString()` set, when the file cannot be read or anything could not be restored |
| `start()`               | Keeps the values of the properties of its components and of their objects, those of the edition, then gives the properties its settings files hold the values of the user, and starts its components, in the order of the project. `false`, with `errorString()` set, when one refuses: those it started are stopped again, and it is edited again, as `stop()` leaves it. Does nothing while it runs |
| `stop()`                | Stops its components, the last one first, has its settings files write the values of the user, then gives every property the value of the edition again. It can be started again |
| `isRunning()`           | Whether it was started and not stopped since; `runningChanged()` is emitted when it changes. While it runs, it is not assembled: `instantiate()`, `rename()`, `remove()`, `Component::bindInterface()` and `unbindInterface()`, `addSettingsFile()`, `removeSettingsFile()` and the changes of a settings file refuse, and `save()` writes the values and the bindings of the edition |
| `components()`, `component(name)` | Its instances, to reach one from the `main`: `application.component(QStringLiteral("Greeter1"))` |
| `setPluginRoot(directory)` | The directory the files of the plugins are relative to in a project; the directory of the application by default |
| `addCommandLineOptions(parser)`, `applyCommandLine(parser)` | Add `--plugin-dir` and `--plugin-root` to a `QCommandLineParser`, then do what they ask once it processed the command line: a `--plugin-dir` that is not a directory is skipped, with a warning |
| `scanPluginDirectory(directory)` | Lists the plugins of a directory after those it found already, as `--plugin-dir` does: one that is not a directory is skipped, with a warning |

An application can also be assembled without a project, while it does not run: `instantiate(componentId)` creates a component in it, `rename(component, name)` names it, unless the name is empty or the one of another instance, `Component::bindInterface()` binds it, `remove(component)` destroys it, which unbinds what was bound to its interfaces, `componentsChanged()` being emitted once a component is instantiated or removed, `unloadPlugin(pluginId)` removes the components of a plugin, those `componentsOf(pluginId)` lists, then unloads it, unless the application runs, and `save()` returns the project of what was assembled. `read()` and `load()` are the two halves of `open()`, for who needs the project itself, as NebulaStudio does for what it adds to it. `description()` and `setDescription()` are the description the project holds, replaced by `load()`, emptied by `clear()`.

Some instances are copied as a piece of a project: `saveInstances(instances)` writes the `plugins` they are from, the `components`, in the order they were instantiated, with their properties, a galaxy with its file whole and the values it exposes, and the `bindings` between them, none to another instance; a stargate is left out, as are the instances that are not where the first one is. `insertInstances(instances, galaxy, problems)` places such a piece in `galaxy`, or in the application for `nullptr`, as `load()` places a project, and returns the instances placed, in their order: each keeps its name unless another instance has it there, and is named then after it with the first number after its own that is free (`Counter3` for `Counter2`, `Display2` for `Display`), the bindings between them following the names they were given. Their plugins are found by their id, then loaded; `problems` tells what could not be restored, a property say, then what the galaxies among them miss. Nothing is placed, with `errorString()` set, while the application runs, when one of their plugins is unknown or cannot be loaded, and when one of them cannot be placed, a galaxy that would hold itself say. NebulaStudio copies and pastes its instances that way.

A project file is a galaxy: `Universe::readGalaxy(filePath, error)` reads what it is without loading it, a `Nebula::GalaxyInfo` with its `name`, the one of its file without its extension, its `description` and the ids of its `plugins`, or `std::nullopt`, with `error` set, when `read()` cannot read it. `missingPlugins(galaxy)` lists those of its plugins the application knows none of by their id, among the plugins it found, loaded or not: when there are none, the galaxy can be loaded whole; otherwise it is loaded without the components of those plugins. NebulaStudio lists the galaxies of a directory that way.

`instantiateGalaxy(filePath, name)` places a galaxy in the application: a `Nebula::Galaxy`, a component that Core builds itself, of id `Nebula.Galaxy`, named `name` or after its galaxy and a number, which owns the components of its file, bound and set as the file has them, its settings files, and the galaxies it holds, at paths relative to its file. Its plugins are found by their id among those the application found, not by their file, and loaded when they are not yet. It returns `nullptr`, with `errorString()` set, while the application runs, when the file cannot be read, and when it would hold itself, or the file of the application, directly or not. Otherwise it is placed with all its file holds that can be, as `load()` opens a project: a plugin that is unknown or cannot be loaded leaves out its components, and what was bound to them or exposed of them, and a galaxy whose file cannot be read is left out. `Galaxy::problems()` tells what it misses, a sentence each: what could not be restored of its own file first, its plugins before the rest, then what the galaxies it holds miss, each told in its galaxy (`In Clock1: ...`), read again at each call: a galaxy it holds read again since misses nothing more there once its file is mended. `ownProblems()` tells only the first, what saving it leaves out of its file. `problemsChanged()` tells when what a galaxy misses may have changed while the components of the application did not: a galaxy read again or restored, or one that misses something placed in another galaxy, removed from it or renamed there. A `Galaxy` tells its `filePath()`, its `galaxyName()`, its `description()`, its `components()`, `component(name)` and `settingsFiles()`, and the `project()` its file holds. Started, it starts its components in their order, refusing as soon as one refuses, and stops them the other way round. Its settings files are started and stopped with those of the application, `settingsFile()` finds them, and they are named after it, its name and a dot before the name its file gives them, the names of the galaxies it is in first: each instance writes its own, which `rename()` renames. `components()` lists the galaxies, not what they hold; `componentsOf(pluginId)`, and so `unloadPlugin()`, counts the galaxies that hold a component of the plugin. `filePath()` and `setFilePath()` are the file of the project, which `open()` sets: its galaxies are written relative to its directory by `save()`, and read from it by `load()`.

What a galaxy has is what its stargates expose. `addStargate(name)` adds a `Nebula::Stargate` to the application, a component Core builds itself, of id `Nebula.Stargate`, named `name` or `Stargate1`, `Stargate2`..., unless the application runs. `exposeInterface(exposure, name, type)` exposes an interface of a type, `QMetaType::fromType<QWidget*>()` say: with `Nebula::Exposure::Provided`, the galaxy provides it and the stargate consumes it, mandatory, from one of its components; with `Nebula::Exposure::Consumed`, the galaxy consumes it and the stargate provides it to its components. They are then bound with `bindInterface()`, as those of any component. `exposeProperty({name, component, object, property})` exposes a property a project saves of one of its components, the component itself or one of its objects, or one a galaxy among them exposes, `object` being that galaxy and `property` the name it exposes it as. `renameInterface()`, `removeInterface()`, `renameProperty()` and `removeProperty()` change it, `interfaces()` and `properties()` list what it exposes, and `changed()` tells when it changes. A name is refused when another stargate of the galaxy exposes it the same way, and nothing is changed while the application runs: `isChangeable()` tells it. Changed in a galaxy placed, a stargate changes what the galaxy has at once: an interface exposed is provided or consumed by the galaxy, what is bound to one renamed stays bound, and what was bound to one removed no longer is; one the galaxy consumes is mandatory as the galaxy is read, when one of its components needs it, not when it was exposed since. In the application itself, which nothing places, a stargate only passes what its components give it. Placed, a `Galaxy` provides and consumes the interfaces its stargates expose, the pointer passing as it is, and so does its availability: when the one that provides it withdraws it, those that consume it on the other side are told before it goes; one it consumes is mandatory when one of its components needs it. `Galaxy::exposedProperties()` and `exposedProperty(name)` give the properties it exposes, each with the component and the object it is the property of, which are set on them: `save()` writes their values with the galaxy, and `load()` gives them back.

A galaxy placed is assembled through any of its instances, as the application is, while it does not run: `instantiate(componentId, name, galaxy)`, `instantiateGalaxy(filePath, name, galaxy)` and `addStargate(name, galaxy)` add to `galaxy`, one of the galaxies of the application or of those they hold, a component named among its own, `addSettingsFile(galaxy)` a settings file, and `rename()`, `remove()` and `removeSettingsFile()` act wherever the component or the file is; `galaxyOf(component)` tells the galaxy a component is in, `nullptr` in the application, and `components(galaxy)` the components of a galaxy, or of the application for `nullptr`. A galaxy that would hold the file of the galaxy it is placed in, directly or not, is refused. `saveGalaxy(galaxy)` returns the project its file is to hold, written as `save()` writes the application: its description, its components, their values and bindings, the files of its galaxies relative to its own, and its settings files under the names its file gives them; the values of what it exposes are those of the instance. Once that file is written, `galaxies(filePath)` lists the instances of the file, wherever they are, and `reloadGalaxy(galaxy)` reads one again from it, in place: its components and its settings files are destroyed, after `Galaxy::aboutToBeReloaded()`, then those of its file are placed, before `Galaxy::reloaded()`; it keeps its name, the values of the properties it still exposes, and what is bound to its interfaces, and what they are bound to, under the names they still have. It returns what could not be restored, a sentence each, a link to an interface no longer exposed, say, or the components of a plugin that is unknown, left out as when it is placed, and changes nothing while the application runs, nor when the file cannot be read.

Its settings files, `settingsFiles()`, keep the values the user gives some properties, from one run to the next; `Nebula::SettingsFile` is one of them. When the application starts, before any of its components is started, each file gives the properties it holds the values it has for them; a file that does not exist yet is first written with the values of the project, their default values, and a file that cannot be read is set aside, a `.bak` added to its name, then written again. While the application runs, what changes these properties is written to their files, changes made together being written once; when it stops, each file is written a last time, then the properties have their default values again, which `save()` writes, even while it runs. `settingsFileFailed()` tells when a file cannot be read or written: the application runs all the same. `addSettingsFile()` adds a file, named `settings.json`, or `settings2.json`, `settings3.json`... when another file has that name, `settingsFile(entry)` tells which one holds a property, `settingsFile(fileName)` which one has a name, whatever its case, and `removeSettingsFile()` removes one; a `SettingsFile` has its `setFileName()`, which refuses the name of another file of the application, whatever its case, its `name()`, the one its project gives it, which is its file name in the application and, in a galaxy, the name before which each instance puts its own, `Clock1.` say, changed with `setName()`, its `galaxy()`, `setDirectory()`, `add({component, object, property})`, the object being the component itself or one of its objects, `remove()`, and `writeDefaults()`, which writes the values of the project to its file while the application does not run. While the application runs, its settings files stay as they are: `addSettingsFile()` returns `nullptr`, `removeSettingsFile()` returns `false`, and the `setFileName()`, `setName()`, `setDirectory()`, `add()` and `remove()` of a file return `false`, changing nothing, with its `errorString()` set; only an entry whose object is destroyed leaves it. `readValues(why)` reads what its file holds now for each of its entries, in their order, of the type of their properties: an invalid `QVariant` for one it holds no value for, or a value the property cannot have, and `std::nullopt`, with `why` set, when the file cannot be read, which it leaves as it is. `writeValue(entry, value)` writes a value to its file for one of its entries, what else the file holds kept, creating it when it does not exist: the value the property has the next time the application starts. It returns `false`, writing nothing, with `errorString()` set, while the application runs, which writes the file itself, for a value the property cannot have, and when the file cannot be read or written.

The [exemple](exemple/) folder holds `ExampleUniverseApp`, which runs the project given on its command line until its last window is closed: assemble a `Ticker` and a `Window` in NebulaStudio, save them as `scene/clock.nbp`, then run `ExampleUniverseApp scene/clock.nbp` from `<build>/bin` (`<build>/bin/<config>` with Visual Studio). It takes `--plugin-dir` and `--plugin-root` too: `ExampleUniverseApp --plugin-dir ../external-plugins scene/clock.nbp` finds `ExternalPlugin` there even when the project no longer leads to its file (`../../external-plugins/<config>` with Visual Studio). With a `ProfileSelector` in place of the `Ticker`, and a settings file that holds its `profile`, the profile chosen in the window is the one it shows the next time. The main window of `WidgetsPlugin` runs the same way, its plugin being next to the application: closing it ends the application.

---

## 🤝 Contributing

The coding conventions the code follows, from formatting and naming to commits and pull requests, are described in [CONVENTIONS.md](CONVENTIONS.md) (in French). What changes from one version to the next is listed in [CHANGELOG.md](CHANGELOG.md), and told in more detail in the notes of each release, in [docs/release-notes](docs/release-notes/).

Each class of Core, and those of NebulaStudio that need no window, has its Qt Test executable in [tests](tests/), data-driven wherever it can be. They are built with the rest (`-DNEBULA_BUILD_TESTS=OFF` leaves them out) and run by CTest from the build directory, with no window shown:

```bash
ctest -C Debug --output-on-failure
```

The CI runs them on each pull request, and measures what they cover of the code. [SonarQube Cloud](https://sonarcloud.io/project/overview?id=Shuko83_Nebula) then analyzes the code, and the CI fails when what a pull request adds or changes does not pass the quality gate of the project, Sonar way: the rating A in security, reliability and maintainability, 80 % of its lines covered by the tests, 3 % of them duplicated at most, and each of its security hotspots reviewed. How to run, debug and write them, and measure what they cover, is described in [docs/testing.md](docs/testing.md) (in French).

---

## 📄 License

Nebula is licensed under the [Mozilla Public License 2.0](LICENSE). Copyright (C) 2026 Fabien Di Grande.

- Anyone may use, modify and distribute Nebula, in a product of any kind, commercial or not.
- A plugin or an application built on Nebula keeps the license its author chooses, open or closed.
- A file of Nebula stays under the MPL, modified or not: whoever distributes Nebula, as source or as binaries, says where the source of these files is found, with the changes made to them.
- The headers `nebula_add_plugin()` generates for a plugin come from files of Nebula and stay under the MPL too; the sources of the plugin do not.

This summary does not replace the [license](LICENSE). Each source file carries a two-line notice (copyright and `SPDX-License-Identifier: MPL-2.0`); for the files that cannot, such as `plugin.json.in`, the notice is this one:

> This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0. If a copy of the MPL was not distributed with this file, You can obtain one at https://mozilla.org/MPL/2.0/.

The license covers the files of this repository: Qt and the `CMakeUtils` submodule are separate works, under their own terms. So is Space Grotesk, the font of the titles of NebulaStudio, which `NebulaStudio.exe` holds: it is under the [SIL Open Font License 1.1](NebulaStudio/resources/fonts/OFL.txt), copied next to NebulaStudio in the package.
