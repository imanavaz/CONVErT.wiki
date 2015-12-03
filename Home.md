
<div><span style="font-size:10pt;background-color:transparent">This manual briefly describes how to use CONVErT for visualization and transformation. It has been designed to cover a broad spectrum of tasks. It covers following topics:&nbsp;</span></div>
<div>
<ol><li>Generating visualizations</li>
<li>Transforming models using their visualizations</li>
<li>Defining new functions</li>
</ol>
<div><br>
</div>
<div><b>1. Generating visualizations</b></div>
<div><br>
</div>
<div>To generate a visualization, elements of the model file should be mapped to available visual notations. Assume input model to be visualized is an XML file containing sales records of a company. This XML file should be first loaded to CONVErT's visualization using the provided menu option as in Figure 1. This will open a dialog where you can select your file.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Open%20Input.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Open%20Input.png"></a></div>
</div>
<div>
<div style="text-align:center"><font size="2"><b style="background-color:transparent">Figure 1.</b><span style="background-color:transparent">&nbsp;Loading input models into CONVErT.</span></font></div>
</div>
<div><br>
</div>
<div>Loaded input files will appear on right side of the GUI as a tree as in Figure 2. Each element in this three represent an XML element or an XML attribute. Elements and attributes are represented differently. For example in Figure 2, Region is an attribute, therefore it is represented by its name and value. Amount, sales, Name and Spreadsheet are elements. Elements can be opened and closed to see their internal element and values.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Loaded%20Model.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Loaded%20Model.png" width="400"></a></div>
</div>
<div>
<div style="text-align:center"><font size="2"><b style="background-color:transparent">Figure 2.</b><span style="background-color:transparent">&nbsp;Loaded input files in CONVErT are represented in the GUI by trees. Click on the image to see larger format.</span></font></div>
</div>
<div><br>
</div>
<div><br>
</div>
<div>Multiple input files can be opened and displayed at the same time. However, only the model being displayed on top will be used for visualization generation. For example in Figure 2, two models are loaded, <i>salesfile</i> and <i>salesfile2. </i>In this example&nbsp;<i>salesfile2</i> will be used for visualization generation (it can be downloaded <a href="https://drive.google.com/file/d/0B6VXEzM81LStVS0wNUdBbU9UZjQ/view?usp=sharing" target="_blank">here</a>). You can close the models you don't need by clicking on the close button marked by X.&nbsp;</div>
<div><br>
</div>
<div>Now lets assume we are generating a bar chart visualization. Each sales record in our bar chart is to be represented by a bar.&nbsp;<span style="font-size:10pt;background-color:transparent">The <i>Predefined Shapes</i> panel on the right side of the GUI provides list of available notations. For this bar chart</span><span style="font-size:10pt;background-color:transparent">, we need to use a bar notation and an empty chart notation and map the corresponding input elements to the notations. Once these notations are defined and mapped to input elements, they will be composed to form visualizations. We will start with the empty chart notation and drag and drop the notation on the <i>Visual Designer</i> canvas as in Figure 3. &nbsp;</span></div>
<div><span style="font-size:10pt;background-color:transparent"><br>
</span></div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/empty%20chart.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/empty%20chart.png" width="400"></a></div>
<div style="text-align:center"><span style="font-size:10pt;background-color:transparent"><b>Figure 3.</b> Using an empty chart notation for bar chart generation. Arrow depicts drag and drop.</span></div>
</div>
<div><br>
</div>
<div>To map input data to notation, you should specify which which element in the model is to be represented by the notation first. Here the Spreadsheet element is to be mapped to the empty chart notation. This can be done by drag and dropping <i>Spreadsheet</i> element in salesfile2 to the chart notation.&nbsp;</div>
<div><br>
</div>
<div>Alternative to drag and dropping, you might want to use the provided <i>Recommendations</i>. For example, accepting the recommendation "Map <font color="#ff0000">Spreadsheet</font>&nbsp;To <font color="#0000ff">HorizontalBarchart</font>" has the same effect as drag and dropping Spreadsheet element on top of the chart notation. These recommendations are provided automatically and updated according to the task at hand. Using this recommendations, i.e. accepting or rejecting them, helps improving the internal learning mechanism on CONVErT by updating its knowledge base. Since this knowledge base is continuously changing, the listed recommendations might be similar or different than the list in Figure 3.&nbsp;</div>
<div><br>
</div>
<div>Then internal elements of input model element should be also mapped to internal notation elements. For example the Spreadsheet element has a <i>SpreadSheetName</i>&nbsp;element which we want to use as name of our chart and <i>Categories</i>&nbsp;element to be used as scale name of the chart. Internal elements of notations are revealed on you right click on the notation as in Figure 4. Right clicking on empty chart will reveal three internal elements of <i>Name</i> (as chart name), <i>ScaleName</i> (Name to be shown bellow the chart) and <i>HBars</i>. These elements are color coded to differentiate representational elements (black) and placeholder elements (red). Representational element depict their value to the notation. Placeholder elements host other visual notations and therefore will be used later in composition of notations.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 4.</b> Mapping input elements to internal elements of notations.&nbsp;<span style="font-size:10pt;background-color:transparent">Arrows depict drag and drop.</span></div>
<div><br>
</div>
<div>As Figure 4 demonstrates to define the mappings, you can drag and drop the input model elements to their corresponding element in the notation. Alternatively selecting the two recommendations "Map <font color="#ff0000">SpreadSheetName</font> To <font color="#0000ff">HorizontalBarchart/Name</font>" and "Map <font color="#ff0000">Categories</font> To <font color="#0000ff">HorizontalBarchart/ScaleName</font>" will have the same effect. After mappings are defined, the notation can be saved using the <i>Tools</i> menu and <i>Save Notation</i> option.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto">
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Save%20notation.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Save%20notation.png"></a></div>
</div>
</div>
<div style="text-align:center"><b>Figure 5.</b> Saving the notations.</div>
<div><br>
</div>
<div>The saved notations will appear in the <i>Designed Visual Elements</i> Panel on the left side of the GUI as in Figure 6. The defined notations in this panel can be reused later for generating various visualizations of the sales file.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Saved%20notations.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Saved%20notations.png"></a></div>
</div>
<div style="text-align:center"><b>Figure 6.</b> Saved notations&nbsp;<span style="font-size:10pt;background-color:transparent">will appear in the Designed Visual Elements Panel</span></div>
<div><br>
</div>
<div><br>
</div>
<div>Next we define our bars. Similar to empty chart notation, we drag and drop a bar notation to Visual Designer and map one of the sales elements to the bar notation as in Figure 7. We could again use recommendations alternatively.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%201.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%201.png" width="400"></a></div>
<div style="text-align:center"><span style="font-size:10pt;background-color:transparent"><b>Figure 7.</b> Mapping sales records to bar notation.&nbsp;</span><span style="font-size:10pt;background-color:transparent">Arrow depicts drag and drop.</span></div>
</div>
<div><br>
</div>
<div>When it comes to mapping internal elements of the sales record and bar notation, we have two values <i>Amount1</i> and <i>Amount2</i> which need to be added up and mapped to bar's value. Therefore we will use available arithmetic functions as in Figure 8. These functions can be accessed from Mapping Functions panel on the left side of the GUI and are used like notations. For example in Figure 8, a summation function is dragged and dropped on Visual Designer canvas. Right clicking on functions reveals their input arguments and their outputs. Here Amount1 and Amount2 will be dragged and dropped on first and second arguments (arg35 and arg36) and function output (output37) is dragged and dropped on bar's value as the arrows in Figure 8 depict. &nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div style="text-align:center"><b>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%202.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%202.png" width="400"></a></div>
</b></div>
<div style="text-align:center"><b>Figure 8.</b> Using summation function to add input values and map to bar notation's value.&nbsp;<span style="font-size:10pt;background-color:transparent">Arrows depict drag and drop.</span></div>
<div><br>
</div>
<div>Now let's assume we want the Colour of our bar to be decided according to the values provided by Amount1 and Amount2 in each sales record. The we would use condition statements. This conditions are also provided in Mapping Functions section. We use an IF statement with two arguments and and three conditions: if both arguments are the same, if first argument is larger than the second and otherwise. We them map both amounts to the arguments of IF statement as in Figure 9. &nbsp; &nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%203.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%203.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 9.</b> Using condition to decide between two input values.&nbsp;<span style="font-size:10pt;background-color:transparent">Arrows depict drag and drop.</span></div>
<div><br>
</div>
<div>The colors to be return if each condition statement is true can be provided by a separate file. Therefore we use a file containing set of colors (this file can be downloaded from <a href="https://drive.google.com/file/d/0B6VXEzM81LStT3p0WkpBWUR3R3M/view?usp=sharing" target="_blank">here</a>). We open the file similar to loading input models and map color values depending on how we want the bars to look like. For example in Figure 10 we mapped blue to equal, red to greater than and green to otherwise condition. Since the condition does not have an explicit output, we drag the condition itself to the Colour element of bar notation as indicated in Figure 10.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%204.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20bar%204.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 10.</b> Defining color of bar's notation using conditions. Arrows depict drag and drop.</div>
<div><br>
</div>
<div><span style="font-size:10pt;background-color:transparent">Finally the sales </span><i style="font-size:10pt;background-color:transparent">Region</i><span style="font-size:10pt;background-color:transparent">&nbsp;will be directly mapped to bar's </span><i style="font-size:10pt;background-color:transparent">BName </i><span style="font-size:10pt;background-color:transparent">and we can save the notation.&nbsp;</span></div>
<div><br>
</div>
<div>Now that required notations are defined, we should compose them to generate our bar chart visualization. This composition will be done using the specialized Composition canvas as in Figure 11. Both defined notations are available in <i>Designed Visual Elements</i> section on the right side of the GUI. We should drag and drop these to the composition canvas. The parent notation (here the empty chart) will need to be mapped to <i>Start</i> element. If the <i>Start</i> element is not showing, right clicking on the black dot will bring the <i>Start</i> element. Drag and dropping the chart notation to <i>Start</i> will result in an arrow being generated between them automatically. These arrows are provided by CONVErT to help tracking composition in complex visualizations. Similarly the bar notation will be mapped to the <i>HBars</i> placeholder of the chart notation. This will indicate that the bars resulting from the visualization will be inserted in the empty chart notation inside the placeholder element.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Composing%20bar%20chart.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Composing%20bar%20chart.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 11. </b>Composing char and bar notations to generate bar chart visualization.</div>
<div><br>
</div>
<div>Note that in Figure 11 we have close the <i>Colors</i> input file and <i>salesfile</i> as we did not need them anymore. Also, when composing notations we should always have the input file that we are visualizing available on top of the input panel as the composition will be generated for the selected input there.&nbsp;</div>
<div><br>
</div>
<div>Once composition is done, we can generate the composition using the Tools menu, <i>Generate Composition</i> option as in Figure 12. The system will ask for two names for the generated transformation file and the resulting visualization file. Once you provide these names, the transformation and the visualization file will be generated and the resulting visualization will be shown in the corresponding visualization canvas.&nbsp;</div>
<div><br>
</div>
<div>If a mistake was made or you were not happy with the layout of the notations on composition canvas, you can use the <i>Clear Composition Canvas</i> option of the Tools menu to clear the canvas and repeat the process.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Saving%20Composition.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Saving%20Composition.png"></a></div>
<br>
</div>
<div style="text-align:center"><b>Figure 12.</b> Generating notation composition.</div>
<div><br>
</div>
<div>Here since the visualization we were generating is XAML visualization, it has been shown in the <i>XAML Visualisation</i> canvas as in Figure 13. Note how colors are reflected on the bars. If the visualization was Scalable Vector Graphics (SVG), it would have been displayed using the <i>SVG Visualisation</i> panel.</div>
<div><br>
</div>
<div><br>
</div>
<div><b>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Vis%20results.png?attredirects=0" imageanchor="1"><img border="0" height="223" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Vis%20results.png" width="400"></a></div>
</b></div>
<div style="text-align:center"><b>Figure 13.</b> Resulted bar chart visualization.</div>
<div><br>
</div>
<div><br>
</div>
<div><b>2.&nbsp;<span style="font-size:10pt;background-color:transparent">Transforming models using their visualizations</span></b></div>
<div><br>
</div>
<div>To demonstrate how transformation between visualizations can be generated, we use a case study of transforming some of the information represented by Minard's map to the bar chart we generated in previous section. The files for these visualizations can be downloaded <a href="https://drive.google.com/file/d/0B6VXEzM81LStR2lIUVRzZTNsVVk/view?usp=sharing" target="_blank">here</a> and <a href="https://drive.google.com/file/d/0B6VXEzM81LStOFlxWHJFTnViVzQ/view?usp=sharing" target="_blank">here</a>).&nbsp;</div>
<div><br>
</div>
<div>Any visualization could play the role of source or target. Here we consider Minard's map to be the source and the bar chart as target. We need to load these visualizations in CONVErT's Mapper using File menu, <i>Open Source ...</i> and <i>Open Target ...</i> options as in Figure 14.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Mapper%20Load%20source%20target.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Mapper%20Load%20source%20target.png"></a></div>
</div>
<div style="text-align:center"><b>Figure 14.</b> Loading source and target visualizations in CONVErT's Mapper.&nbsp;</div>
<div><br>
</div>
<div>CONVErT's Mapper UI includes panels for viewing source and target visualizations side by side. A slider is provided to resize panels to fit larger visualizations. Figure 15 demonstrates both our source (Minard's map) and target (bar chart) visualizations side by side on ONVErT's Mapper window.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Mapper.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Mapper.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 15.</b> Source and target visualizations on CONVErT's Mapper UI.</div>
<div><br>
</div>
<div>Minard's map provides a comprehensive overview of Napoleon's campaign to invade Russia during 1812 to 1813. Our recreation of this map here depicts Napoleon's troops movements on a map using shapes (we call them troop movement). The shape of these troop movement notations depends on number of troops at starting point of the movement and number of troops at the end of each movement section. These shape depict how the troops have lost their lives along the way and therefore most of the shapes have less number of troops at their end point. Troop movement shapes are overlaid on geographical representation of the actual places on the map and their color represents whether the troops were advancing (here red) or retreating (here black). In this example, we are planing to create a bar chart from the number of troops lost in each movement section.&nbsp;</div>
<div><br>
</div>
<div>Our recreation of Minard's map used two notations, a notation for the map, and a troops movement notation. The bar chart we have generated in previous section is also composed of two notations, a chart and a bar. Given our intention for transformation here, the map notation needs to be mapped to chart notation and the troops movement notations need to be mapped to bars.&nbsp;</div>
<div><br>
</div>
<div>CONVErT can generate bidirectional transformation as long as it is possible. However, this example represents a case where some information will be lost during forward transformation, and therefore the reverse cannot be generated. We call these transformations <i>Lossy Transformations</i>. For example the location of first and second city for each notation will not be used in bar chart. Therefore, this information will be disregarded during forward direction and hence the reverse transformation cannot be automatically generated. &nbsp;</div>
<div><br>
</div>
<div>We start by generating the map notation to chart mapping rule. To perform this transformation, we drag and drop the map on the chart area as in Figure 16. Once a drag enters a visualization, CONVErT highlights the underlying notations as reference to where the drop will be registered. For example in Figure 16 the chart area has been highlighted by red color to indicate that the drop will be registered for chart area and not the bars. This visual feedback greatly help users define correct mapping.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart%201.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart%201.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 16.</b> Dragging the Map to chart area to generate map to chart mapping rule. Arrow depicts drag and drop.</div>
<div><br>
</div>
<div>Similar to visualization generation, internal elements of the notations also needs to be mapped. Accordingly, we right click on both notations (map and chart) and map their internal elements that need to be specified by drag and drop. For example we can map description of the map to Name of the chart. We need to map placeholder elements as well since they specify the composition structure of both visualizations. Figure 17 depicts these mappings.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart%202.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Map%20to%20chart%202.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 17.</b> Mapping internal elements of Map and Chart notations. Arrows depict drag and drop.</div>
<div><br>
</div>
<div>Note that in Figure 17, a live status bar has been provided to help users follow which rule is currently being generated (Bellow right). Here <i>CData -&gt; HorizontalBarchart</i>&nbsp;indicates Campaign Data to Bar chart transformation. Once mappings are specified, the transformation (mapping) rule can be generated by the option provided in Tools menu <i>Save Mapping Rule </i>as in Figure 18.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/save%20rule.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/save%20rule.png"></a></div>
</div>
<div style="text-align:center"><b>Figure 18.</b> Menu options for saving a mapping rule.</div>
<div><br>
</div>
<div>Next we will map troops movement notation to bars. We drag a troop notation to a bar as in Figure 19. Note that it does not make a difference which troop movement or which bar we choose. We just pick one and the system will generalize for other similar notations. Similar to visualization, recommendations are available true a separate panel and you can choose mapping correspondences among them. Recommendation panel also has been shown on Figure 19. Here we have chosen to use the drag and drop interactions.</div>
<div><br>
</div>
<div>We also need to map their internal elements. Right clicking on both notations reveals their internal elements. Troops notations have X and Y coordinates and name of start and end cities, color of the notation, and number of troops entered the movement and number of troops left that indicate the number of troops at the end of the movement. Bar notation however, only has a value, a name and a color. Among these attributes, only the colors have direct correspondence and therefore we map them here by drag and drop as in Figure 19. For the number of troops lost during the movement and the name of each movement we need to use functions.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/troops%20to%20bar%201.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/troops%20to%20bar%201.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 19.</b> Mapping troops notations to bar notation. Arrows depict drag and drop. Users can alternatively use the recommended correspondences.</div>
<div><br>
</div>
<div>Once a notation is mapped to another in Mapper UI, their default representation is provided automatically in the Rule Designer window behind visualizations. If there is a need to use function to generate more complex transformations this UI can be used as in Figure 20. Here we would like to use the name of both start and end cities as the name of each bar. Therefore we will use a dedicated string merging function. This function receives two arguments and merges them with a <i>" to "</i> in between. So if the city names are "Polatzk" and "Botr", this function will return "Polatzk to Botr". City names will be drag and dropped to the arguments of this function and the output will be dragged and drop on BName of the bar (see black arrows in Figure 20). &nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/troops%20to%20bar%202.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/troops%20to%20bar%202.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 20.</b>&nbsp;Using functions to map troops notations to bar notation. Arrows depict drag and drop.</div>
<div><br>
</div>
<div>We don't have an explicit value for number of troops lost during the movement, so we need to calculate this value using the available troops number at the start and end of the movement. To do this we can use a subtraction function. This function receives two arguments and subtracts second argument from the first one and returns a value as output. We use this function to calculate the number of lost troops, i.e. number of troops starting the movement minus number of troops ending the movement will give us the lost troops. See the red arrows of Figure 20 for specification of this value. The output of this function will be mapped to the value of bar notation. We can now save the notation.</div>
<div><br>
</div>
<div>Both required notations for this transformation are now available, so we can generate the transformation. We will do this by using the option provided in Tools menu as <i>Generate and Run Mapping</i> as in Figure 21. The system will ask for a transformation file name and a target file name and runs the mappings.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/run%20mapping.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/run%20mapping.png"></a></div>
</div>
<div style="text-align:center"><b>Figure 21.</b>&nbsp;Generating the transformation.</div>
<div><br>
</div>
<div>Once the result is generated, we can open it as source or target and view the results. The results of this transformation is depicted in Figure 22. As the figure demonstrates, the bars are really large and this is due to the large number of lost troops calculated using the subtraction function. We need to use scaling with our subtraction so that the values can be better shown on the bar chart and for that we need to define a new function. Next section describes how to define new functions using function templates.</div>
<div><br>
</div>
<div>&nbsp;</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/results.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/results.png" width="400"></a></div>
</div>
<div>
<div style="text-align:center"><b>Figure 22.</b>&nbsp;Resulting bar chart visualization.&nbsp;</div>
</div>
<div><br>
</div>
<div><br>
</div>
<div><b>3. Defining new functions</b></div>
<div><br>
</div>
<div>In this section we describe how to define new functions. Previous section described an example where the was a need for a new function to be added for subtracting and re-scaling the values. we will describe how to specify such a function in this section.&nbsp;</div>
<div><br>
</div>
<div>Functions and conditions are located in a file available in <i>&lt;local CONVErT directory&gt;\CONVErT\Resources\Functions.xml</i>. An example of this file is available <a href="https://drive.google.com/file/d/0B6VXEzM81LStNEphZmVJU0MtSWM/view?usp=sharing" target="_blank">here</a>. This file includes set of functions (under arithmetic element) and set of conditions (under reference element) which will be read by CONVErT and added to the mapping functions panel upon start up. To add a new functionality, one has to specify a new function or condition to this file.</div>
<div><br>
</div>
<div>To specify a new function, we can use the template similar to Figure 23 left. This function template includes a name, an image to be shown as function icon, forward operation arguments (args) including inputs and outputs, and revers operation arguments (argsR). Input arguments of the function are listed in inputs given an ID and a description. The ID helps keep track of which arguments are used in the calculation, and the argument descriptions are optional. Outputs also have an ID but instead of the description, they include the actual calculations that are needed to be performed. For example, in our function description (see Figure 23 middle part), we give it a name <i>Subtract and scale down</i> and an arbitrary image icon (we used a calculator). We use three inputs, first two for the numbers that are needed to be subtracted, and the third the scaling factor that is the number that the subtraction results will be divided by. So the out put of the function would be <i>( arg1 - arg2 ) / arg3</i>. Note the usage of argument IDs after <i>arg. </i>This formula will be included in the output for calculation.&nbsp;</div>
<div><br>
</div>
<div>The format of this formula depends on the transformation language that will be generated. For example, here we are generating XSLT with CONVErT and therefore division is specified by <i>div. </i>In case other transformation language was being used, the format would have been different and according to the syntax of that language.</div>
<div><br>
</div>
<div>We also need to specify a reverse operation for the function. The reverse operation will only have one input argument (output of the forward operation) and will generate three outputs. This function is a <i>Lossy</i> function, i.e. we will not have access to the original values when calculating the reverse. Therefore, generating the exact reverse is impossible. For the sake of completeness, we have chosen to divide the input by 3 and put is as the three outputs of the reverse operation. CONVErT reads this function template and generates a function to be used inside framework as Figure 23 right. Note that the argument IDs have changed. This is due to automatic assignment of ID at runtime. Order of the arguments however are the same and will not change.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/Function%20template.png?attredirects=0" imageanchor="1"><img border="0" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/Function%20template.png"></a></div>
</div>
<div style="text-align:center"><b style="font-size:10pt;background-color:transparent">Figure 23. </b><span style="font-size:10pt;background-color:transparent">Function template (left), new function definition (middle), and the resulting function (right).</span><span style="font-size:10pt;background-color:transparent">&nbsp;</span></div>
<div><br>
</div>
<div>We here use the function for specifying the previous section's mapping between troops movement notation and bar notation. We will again use the rule designer to specify the mapping. We need to repeat the operation and use the merging function for city names. Then we will use the newly defined function for calculating the number of troops lost and scaling the number down by the factor of 1000.&nbsp;<i>TroopsEntered</i> and <i>TroopsLeft</i>&nbsp;values would be similarly mapped to the first two arguments of the new function. To specify the scaling factor, we need to specify a value. A special UI section on the right has been designed to specify arbitrary values to be used in functions. Here we specify 1000 and click on the add button too add it to the empty list of variables. If the value to be specified was a string (perhaps for using in merging function or in conditions, we would have to tick the <i>Is String </i>check box and then add the value to the list. Values in the list can be dragged and dropped on function arguments. So we drag and drop the <i>1000</i>&nbsp;value on the third argument of the function. Finally we map function's output to bar notation's <i>Value</i>. We can now save the mapping. &nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/New%20function%20for%20mapping.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/New%20function%20for%20mapping.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 23.</b> Using the newly defined function in transformation of troops notation to bar notation. Arrows depict drag and drop.</div>
<div><br>
</div>
<div>Once we specified the two mapping rules required for this transformation, we can generate the transformation and see the result similar to previous example. Figure 24 shows the result of this transformation using the newly specified function and transformation rules.</div>
<div><br>
</div>
<div><br>
</div>
<div>
<div style="display:block;text-align:center;margin-right:auto;margin-left:auto"><a href="https://sites.google.com/site/swinmosaic/projects/convert/manual/results2.png?attredirects=0" imageanchor="1"><img border="0" height="212" src="https://sites.google.com/site/swinmosaic/projects/convert/manual/results2.png" width="400"></a></div>
</div>
<div style="text-align:center"><b>Figure 24</b>. Final bar chart visualization.</div>
<div><br>
</div>
</div>
<div>This manual was generated using revision 494 of CONVErT. The concepts and procedures described here are applicable to earlier versions as well.</div>
<div><br>
</div>
<div>That's all folks.&nbsp;</div>
<div><br>
</div>
<div><br>
</div>
<div><br>
</div>
