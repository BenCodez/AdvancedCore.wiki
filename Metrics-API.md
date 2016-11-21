Want to add your plugin on metrics? Take a look at the following

For MCStats:

	try {
		MCStatsMetrics metrics = new MCStatsMetrics(this);
		metrics.start();
	} catch (IOException e) {
		plugin.getLogger().info("Can't submit metrics stats");
	}

"this" is the main class.

For BStats:

        try {
		BStatsMetrics metrics = new BStatsMetrics(this);
	} catch (IOException e) {
		plugin.getLogger().info("Can't submit metrics stats");
	}

"this" is the main class.