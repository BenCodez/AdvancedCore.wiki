Want to add your plugin on metrics? Use the following:

	try {
		Metrics metrics = new Metrics(this);
		metrics.start();
		plugin.debug("Loaded Metrics");
	} catch (IOException e) {
		plugin.getLogger().info("Can't submit metrics stats");
	}

"this" is the main class.