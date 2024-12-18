# Hardware

# Interfacing with devices
The MMRC rule is that the integration should never interface directly with devices. Instead, it should interact with a third-party maven dependency. This way, MMRC can share code with the Java community and keep the project maintainable.

Once you have your library ready and published to maven central repository, add it to your dependencies. It will now be time to implement the hardware connection.