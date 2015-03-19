<h4>Tutorial</h4>

<hr />

To create a beautiful figure using PlotPub, all you need to know is how to use the set-plot-properties (<code>setPlotProp</code>) function. It has the following syntax:

[matlab]
function h = setPlotProp(opt, hfig)
[/matlab]

where, <code>opt</code> is the options structure that controls the figure properties and <code>hfig</code> is figure handle.

Let us walk you through an example. Assume that we have data for 3 cycle of a 50 Hz AC voltage signal:

[matlab]
clear all;

%% lets plot 3 cycles of 50Hz AC voltage
f = 50;  % frequency
Vm = 10; % peak
phi = 0; % phase

% generate the signal
t = [0:0.0001:3/f];
th = 2*pi*f*t;
v = Vm*sin(th+phi);

% plot it
figure;
plot(t*1E3, v);
[/matlab]

where, <code>f</code> is the frequency, <code>Vm</code> is the peak voltage, <code>t</code> is time and <code>v</code> is the AC voltage signal. Result? An utterly ugly looking figure punching at your face:

<a href="http://masumhabib.com/wp-content/uploads/2014/09/ugly.png"><img class="aligncenter size-full wp-image-1325" src="http://masumhabib.com/wp-content/uploads/2014/09/ugly.png" alt="MQGv1.3: ugly" width="560" height="420" /></a>

Now, let us add some spices. Let us set the labels:

[matlab]
% change settings
opt = [];
opt.XLabel = 'Time, t (ms)';   % xlabel
opt.YLabel = 'Voltage, V (V)'; % ylabel
[/matlab]

If we want to save the plot in a file, we have to assign a file name:

[matlab]
% Save? comment the following line if you do not want to save
opt.FileName = 'plotSimple1.png';
[/matlab]

Finally, call the <code>setPlotProp</code> function to apply the settings and export it:

[matlab]
% apply the settings
setPlotProp(opt);
[/matlab]

The resulting plot should look like:

<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotSimple1.png"><img class="aligncenter size-full wp-image-1321" src="http://masumhabib.com/wp-content/uploads/2014/09/plotSimple1.png" alt="MQGv1.3: Simple plot" width="4514" height="2500" /></a>

The full source code for this plot, <code>plotSimple.m</code>, can be found inside the <code>examples</code> folder.

We can change color, linewidth, linestyle etc:

[matlab]
opt.Colors = [0, 0, 0];   % [red, green, blue]
opt.LineWidth = 2;        % line width
opt.LineStyle = {'--'};   % line style: '-', ':', '--' etc
[/matlab]

<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotLineStyle.png"><img class="aligncenter size-full wp-image-1317" src="http://masumhabib.com/wp-content/uploads/2014/09/plotLineStyle.png" alt="MQGv1.3: Line style" width="4514" height="2500" /></a>

See <code>plotLineStyle.m</code> for full source code. We can also change scale, axis limit, tick and grid:

[matlab]
opt.YScale = 'log';     % 'linear' or 'log'
opt.YLim = [1E-3, 1E3]; % [min, max]
opt.YTick = [1E-3, 1E-1, 1E1, 1E3]; %[tick1, tick2, .. ]
opt.YGrid = 'on';       % 'on' or 'off'
[/matlab]

<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotSimpleLog2.png"><img class="aligncenter size-full wp-image-1322" src="http://masumhabib.com/wp-content/uploads/2014/09/plotSimpleLog2.png" alt="MQGv1.3: Simple log scale" width="4560" height="2500" /></a>

or create a log-log plot:

[matlab]
opt.YScale = 'log';     % 'linear' or 'log'
opt.XScale = 'log';     % 'linear' or 'log'
opt.YLim = [1E-3, 1E3]; % [min, max]
opt.YTick = [1E-3, 1E-1, 1E1, 1E3]; %[tick1, tick2, .. ]
opt.YGrid = 'on';       % 'on' or 'off'
opt.XGrid = 'on';       % 'on' or 'off'
[/matlab]

<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotSimpleLogLog.png"><img class="aligncenter size-full wp-image-1323" src="http://masumhabib.com/wp-content/uploads/2014/09/plotSimpleLogLog.png" alt="MQGv1.3: Simple log log" width="4560" height="2553" /></a>

See <code>plotSimpleLog.m</code> and <code>plotSimpleLogLog.m</code> for full source code.

Creating multiple plots in a single set of axes is also easy:

[matlab]
% generate the signal
t = [0:0.0001:3/f];
th = 2*pi*f*t;
v1 = Vm*sin(th);
v2 = Vm*sin(th - phi);
v3 = Vm*sin(th - phi*2);

% plot them
figure;
plot(t*1E3, v1);
hold on;
plot(t*1E3, v2);
plot(t*1E3, v3);
hold off;

% change settings
opt = [];
opt.XLabel = 'Time, t (ms)';   % xlabel
opt.YLabel = 'Voltage, V (V)'; % ylabel
opt.YTick = [-10, 0, 10];      % [tick1, tick2, .. ]
opt.YLim = [-11, 11];          % [min, max]

% Save? comment the following line if you do not want to save
opt.FileName = 'plotMultiple.png';

% apply the settings
setPlotProp(opt);
[/matlab]

result:
<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotMultiple.png"><img class="aligncenter size-full wp-image-1319" src="http://masumhabib.com/wp-content/uploads/2014/09/plotMultiple.png" alt="MQGv1.3: Multiple plots" width="4514" height="2500" /></a>

The full source is given in <code>plotMultiple.m</code>. We can change the linestyle, color etc and add a legend:

[matlab]
opt.XLim = [0, 80];            % [min, max]
opt.Colors = [                 % three colors for three data set
    1,      0,       0;        % data set 1
    0.25,   0.25,    0.25;     % data set 2
    0,      0,       1;        % data set 3
    ];
opt.LineWidth = [2, 2, 2];       % three line widths
opt.LineStyle = {'-', '-', '-'}; % three line styles
opt.Markers = {'o', '', 's'};
opt.MarkerSpacing = [15, 15, 15];
opt.Legend = {'\theta = 0^o', '\theta = 45^o', '\theta = 90^o'}; % legends
[/matlab]

<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotMarkers.png"><img class="aligncenter size-full wp-image-1318" src="http://masumhabib.com/wp-content/uploads/2014/09/plotMarkers.png" alt="MQGv1.3: Multiple plots markers" width="4514" height="2500" /></a>

Here, <code>opt.Colors(1,:)</code>, <code>opt.LineWidth(1)</code> and <code>opt.LineStyle{1}</code> set properties of data set 1 and so on. The full source is given in <code>plotMarkers.m</code>.

By default, <code>plotPub</code> creates figures with 6in x 2.5in box size. You can easily change the figure size using the following code.

[matlab]
opt.BoxDim = [7, 3]; %[width, height] in inches
[/matlab]

This code creates a figure with 7in x 3in box.<a href="http://masumhabib.com/wp-content/uploads/2014/09/plotSize.png"><img class="aligncenter size-full wp-image-1324" src="http://masumhabib.com/wp-content/uploads/2014/09/plotSize.png" alt="MQGv1.3: Size" width="5114" height="2500" /></a>See <code>plotSize.m</code> for more details.

You can also load a previously saved MATLAB fig file and export it using <code>setPlotProp</code>:

[matlab]
clear all;

% load previously generated fig file
figFile = 'single.fig';
open(figFile)

% change settings
opt.XLabel = 'Time, t (ms)'; % xlabel
opt.YLabel = 'Voltage, V (V)'; %ylabel
opt.BoxDim = [6, 5]; %[width, height]

% Save? comment the following line if you do not want to save
opt.FileName = 'plotSize.png';

% apply
setPlotProp(opt);
[/matlab]
