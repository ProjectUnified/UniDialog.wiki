# Add dependency

Add `io.github.projectunified:uni-dialog-spigot` to your build tools

For example, here is the dependency for Maven:
```xml
<dependency>
    <groupId>io.github.projectunified</groupId>
    <artifactId>uni-dialog-spigot</artifactId>
    <version>VERSION</version>
</dependency>
```

Check [here](https://central.sonatype.com/artifact/io.github.projectunified/uni-dialog-spigot) for more information on other build tools

Check [here](https://projectunified.github.io/UniDialog/io/github/projectunified/unidialog/spigot/package-summary.html) for the JavaDoc

# Basic Usage

## Create a Dialog Manager

Create a SpigotDialogManager like this:
```java
SpigotDialogManager dialogManager = new SpigotDialogManager(plugin);
```

## Register the Dialog Manager

Simply call the `register` method

```java
dialogManager.register()
```

## Create a Dialog

The preferred way is to construct a Dialog and call its `opener` to get the `DialogOpener`. The `DialogOpener` is preserved and used to open the dialog for the player.

```java
DialogOpener dialogOpener = dialogManager.createConfirmationDialog()
        .title("Sample Dialog")
        .canCloseWithEscape(true)
        .afterAction(Dialog.AfterAction.CLOSE)
        .body(builder -> builder.text().text("This is a sample dialog. Do you want to proceed?"))
        .input("name", builder -> builder.textInput().label("Enter your name:"))
        .yesAction(builder -> builder.label("Confirm"))
        .noAction(builder -> builder.label("Cancel"))
        .opener();
```

## Open the Dialog

```java
UUID playerUUID;
dialogOpener.open(playerUUID);
```

# Known limitation

- ItemBody is not supported