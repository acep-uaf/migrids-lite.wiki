All units that MiGRIDS Lite expects are in kilowatt (kW) for power, and in killowatt-hour (kWh) for energy.

- **Load**: an hourly timeseries of the electrical load to be met. Must be of the same length as the resource.
- **Resource**: an hourly timeseries of the renewable energy available. In MiGRIDS Lite, it is energy agnostic, so it can be wind, solar, or any other source. It must be of the same length as the load.
- **Spinning reserve**: also known as operating reserve, it is the overhead capacity needed if either the resource availability drops or the load increases.
- **Storage**: an energy storage device defined by rated input/charge, output/discharge, and storage capacity.