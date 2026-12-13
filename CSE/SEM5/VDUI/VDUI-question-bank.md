# **VDUI question bank, one line each** 

UE24CS342AA9 · Visualization of Data, Understanding and Interpretation · 480 questions, 120 per unit 


## **Unit 1 · Foundations of Visualization, Data Interpretation** 

**Q1.1 Explain the standard data-to-decision analytics workflow and identify the stage where visualization acts as the primary bridge.** [Foundations of Visualization & the AI Pipeline] 

Collect, clean, visualise, discover insight, decide. Visualization is the bridge at stages three and four: it is where a human actually reads the pattern that drives the decision. 

**Q1.2 Differentiate between exploratory analysis and explanatory analysis in terms of their intended audience and primary objective.** [Foundations of Visualization & the AI Pipeline] 

Exploratory is for the analyst: fast, iterative, many charts, no fixed question, hunting hypotheses. Explanatory is for an audience: one curated chart carrying one message, chosen after exploration is done. 

**Q1.3 Analyze the role of visual diagnostics during the initial data exploration phase of the machine learning pipeline.** [Foundations of Visualization & the AI Pipeline] 

Before training, visual diagnostics audit the data: histograms for distributions and gaps, box plots for outliers, scatter plots for relationships, missing-value maps. They catch errors that would otherwise train the model on nonsense. 

**Q1.4 Describe how Loss Curves are used to distinguish between underfitting, overfitting, and good fit during model training.** [Foundations of Visualization & the AI Pipeline] 

Plot training and validation loss against epochs. Both high and flat means underfitting; training falling while validation rises means overfitting; both falling and flattening close together means good fit. 

**Q1.5 Explain the mathematical relationship between Precision, Recall, and the F1-Score as visualized through a confusion matrix.** [Foundations of Visualization & the AI Pipeline] 

Precision is TP/(TP+FP), recall is TP/(TP+FN), F1 is their harmonic mean 2PR/(P+R). The confusion matrix supplies TP, FP, FN and TN, so all three numbers are read straight off its cells. 

**Q1.6 Discuss the importance of Explainable AI (XAI) and how visualizations like SHAP or Feature Importance plots contribute to model transparency.** [Foundations of Visualization & the AI Pipeline] 

A black-box model gives a number, not a reason. Feature importance, SHAP and partial dependence show which inputs drove a prediction, so the model can be trusted, debugged and defended. 

**Q1.7 Using John Snow's 1854 Cholera Map as a case study, describe how spatial visualization can reveal trends that are invisible in raw data tables.** [Foundations of Visualization & the AI Pipeline] 

Snow plotted cholera deaths as dots on a street map. The cluster around the Broad Street pump, and its absence elsewhere, exposed a water-borne source that no table of deaths by district showed. Position made the cause visible. 

### **Q1.8 Compare the roles of humans and computers in the visualization process, specifically focusing on hypothesis generation versus** 

**rapid computation.** [Foundations of Visualization & the AI Pipeline] 

Humans supply domain knowledge, hypothesis generation and judgement; computers supply scale, speed and rendering. The machine cannot decide what matters, the human cannot scan a million rows, so the split is forced. 

**Q1.9 Describe the concept of "Human-in-the-loop" visualization and its necessity in solving ill-defined analysis problems.** [Foundations of Visualization & the AI Pipeline] 

Human-in-the-loop means the analyst steers: framing the question, choosing what to view, accepting or rejecting what the system surfaces. It is needed because most analysis problems are ill-defined, so no fixed pipeline knows what to look for. 

**Q1.10 Detail the data preprocessing steps required before a dataset is ready for high-quality visualization.** [Foundations of Visualization & the AI Pipeline] 

Clean, reshape to tidy form, handle missing values, remove duplicates, fix types and units, then explore. Preprocessing decides what the chart can honestly say, so it comes before the first plot. 

**Q1.11 How does the "Garbage In → Garbage Out" principle apply specifically to data visualization quality?** [Foundations of Visualization & the AI Pipeline] 

Visualization cannot repair bad data, it amplifies it. Missing values, duplicates and wrong types become confident-looking patterns, and the cleaner the chart the more trustworthy the error looks. 

**Q1.12 Explain the Opening-Challenge-Action-Resolution (OCAR) model and its application in technical storytelling.** [Foundations of Visualization & the AI Pipeline] 

Opening sets the situation, Challenge names the problem the data exposes, Action is the analysis or recommendation, Resolution states the outcome. It keeps a technical narrative pointed at a decision. 

**Q1.13 † Contrast the ABDCE (Action-Background-Development-Climax-Ending) story structure with the OCAR model.** [Foundations of Visualization & the AI Pipeline] 

ABDCE is a fiction arc: action first, then background, development, climax, ending. OCAR is decision-shaped and raises the challenge early; ABDCE delays context and builds to a climax, which suits engagement more than a recommendation. 

**Q1.14 † Explain the "Inverted Pyramid" (Lead-Development) structure and why it is effective for executive dashboards.** [Foundations of Visualization & the AI Pipeline] 

Lead with the conclusion, then supporting detail in descending importance. An executive reads the first line and leaves, so the finding, the number and the recommendation must all sit in that line. 

**Q1.15 Discuss the significance of the "Big Idea" when planning a visualization for senior decision-makers.** [Foundations of Visualization & the AI Pipeline] 

The Big Idea is the one sentence the chart must leave behind: your point of view on the data, stated as a full sentence with a stake for the audience. Without it the reader supplies their own, usually wrong, reading. 

**Q2.1 Define visual encoding and explain how raw database variables are translated into visual marks.** [Visual Encoding, Marks, and Channels] Visual encoding is the mapping from data variables to visual properties. Each variable is bound to a mark and a channel, and a scale converts its values into positions, sizes, colours or shapes the eye can read. 

**Q2.2 Differentiate between visual marks (0D, 1D, 2D) and aesthetic channels (position, color, size).** [Visual Encoding, Marks, and Channels] Marks are the geometric things drawn: points (0D), lines (1D), areas (2D). Channels are their variable properties: position, colour, size, shape, angle, width. Marks say what is drawn, channels carry the values. 

**Q2.3 Provide a real-time example of a 0D mark and a 3D volume primitive in technical visualization.** [Visual Encoding, Marks, and Channels] 0D: a dot at a location in a scatter plot, or a point glyph in a 3D render. 3D primitive: a voxel in a CT scan, the smallest box of intensity that the volume renderer stacks into tissue. 

**Q2.4 Analyze why position and scale are considered the most dominant aesthetic channels in two-dimensional graphics.** [Visual Encoding, Marks, and Channels] 

Position on a common scale supports the most precise comparison the eye can make, and a shared axis makes it directly comparable across marks. Length and area need estimation, so they rank below it. 

**Q2.5 Explain the mathematical necessity of bijective, one-to-one mappings between data values and visual aesthetics.** [Visual Encoding, Marks, and Channels] 

A one-to-one scale lets the reader invert the mapping and recover the value, so every data value has exactly one visual value and no two collide. Without it two values look the same and the chart is ambiguous. 

**Q2.6 Describe how visual ambiguity occurs when a scale fails to map unique data values to unique aesthetic values.** [Visual Encoding, Marks, and Channels] 

Ambiguity appears when the scale is many-to-one: several values share a colour bin, a shape or a size, so the reader cannot tell which value produced the mark. The chart looks fine; the reading is not unique. 

**Q2.7 Compare continuous aesthetics (like spatial position) with discrete-only aesthetics (like shape).** [Visual Encoding, Marks, and Channels] Continuous aesthetics (position, size, luminance) take any value in a range, so they carry quantitative data. Discrete aesthetics (shape, line dash, texture) have a few distinct states and can only carry categories. 

**Q2.8 Why is mapping a continuous quantitative variable onto a line dash pattern considered a critical encoding error?** [Visual Encoding, Marks, and Channels] 

Line dash is discrete: solid, dashed, dotted, with nothing meaningful between. A continuous variable mapped onto it loses every intermediate value, so the reader cannot see gradual change or compare magnitudes. 

**Q2.9 Describe the five-axis system and how it allows for the visualization of multiple dimensions simultaneously.** [Visual Encoding, Marks, and Channels] 

The five-axis system puts several variables on one graphic at once: x position, y position, size, colour and shape. Each axis is a separate scale, so five dimensions are encoded without a second chart. 

**Q2.10 Define a "Factor" in the context of qualitative data and explain how its "Levels" can be ordered or unordered.** [Visual Encoding, Marks, and Channels] 

A factor is a qualitative variable; its levels are the categories it takes. Ordered levels (small, medium, large) have a natural sequence and must be shown in it; unordered levels (city names) have none and must not be sorted into a fake ramp. 

**Q3.1 Distinguish between Quantitative (Numerical) and Qualitative (Categorical) data types with examples.** [Dataset and Attribute Types] Quantitative variables are numbers you can do arithmetic on: age, temperature, revenue. Qualitative variables are categories: city, machine type, defect class. Quantitative takes magnitude channels, qualitative takes identity channels. 

**Q3.2 Explain the difference between Discrete and Continuous quantitative variables.** [Dataset and Attribute Types] 

Discrete quantitative takes countable whole values, usually counts, such as orders per day. Continuous takes any value in a range including fractions, such as temperature or duration. Both are ordered; only one has intermediate values. 

**Q3.3 Differentiate between Nominal (unordered) and Ordinal (ordered) qualitative variables.** [Dataset and Attribute Types] 

Nominal categories have no order: cities, colours, machine models. Ordinal categories have a real order: small, medium, large, or low, medium, high severity. Nominal takes hue or shape, ordinal can take an ordered ramp. 

**Q3.4 Describe the characteristics of a Fields dataset type and provide an example from engineering.** [Dataset and Attribute Types] 

Fields are continuous values sampled over space, usually on a grid: temperature at every point, stress across a surface. In engineering, a CFD pressure field or a thermal camera's temperature grid is a field. 

**Q3.5 Explain the structure and typical visualization approach for a Hierarchical/Tree-like dataset.** [Dataset and Attribute Types] 

A hierarchy nests items inside parents. Draw it as a node-link tree for structure, a treemap for size in a fixed space, a sunburst or icicle for depth. Each trades readable depth against space efficiency. 

**Q3.6 Contrast Static datasets with Dynamic datasets in the context of sensor networks and IoT.** [Dataset and Attribute Types] 

A static dataset is complete before analysis: a survey, a year of sales. A dynamic dataset arrives as a stream and changes: IoT sensors, live traffic. Static suits batch charts; dynamic needs time windows and incremental views. 

**Q3.7 Define Sequential, Diverging, and Cyclic ordering directions for ordered attributes.** [Dataset and Attribute Types] 

Sequential runs one way, low to high. Diverging runs two ways from a meaningful centre, profit and loss around zero. Cyclic wraps around, hour of day or month, so the first and last values are neighbours. 

**Q3.8 How does the ordering direction of an attribute influence the selection of a color scale?** [Dataset and Attribute Types] 

Ordering picks the scale: sequential gets one monotonic ramp, diverging gets two ramps around a neutral midpoint, cyclic needs a hue circle that returns to its start. A cyclic attribute on a linear ramp invents a false break. 

**Q3.9 Describe the typical visualization approach for Multivariate/High-dimensional datasets.** [Dataset and Attribute Types] 

Show high-dimensional data by reduction or by many small encodings: scatter plot matrices, parallel coordinates, glyphs, or PCA and t-SNE projections onto two axes. Each trades exact values for a viewable shape. 

**Q3.10 Explain how Network/Graph datasets represent relationships between items through nodes and edges.** [Dataset and Attribute Types] Nodes are entities, edges are relationships. Position shows structure, node size shows importance, edge width shows strength, colour shows type or community. A table becomes a graph once a column references another row. 

**Q4.1 Describe the three biological stages of the vision process from the eye to the visual cortex.** [Human Perception and Biological Factors] The retina samples light, the optic nerve and lateral geniculate nucleus relay it, and the visual cortex reconstructs edges, surfaces, depth and motion. Much of this happens preattentively, before conscious attention. 

**Q4.2 Differentiate between the functions of Cones and Rods in the human retina.** [Human Perception and Biological Factors] 

Cones cluster in the fovea, need good light, and carry colour and fine detail. Rods spread across the retina, work in dim light, and carry motion and coarse shape but no colour. 

**Q4.3 Explain Visual Acuity and specifically define Vernier Acuity.** [Human Perception and Biological Factors] 

Visual acuity is the eye's ability to resolve fine detail, measured as the smallest distinguishable feature. Vernier acuity is the much finer ability to see two lines are misaligned, which is why position comparisons beat length comparisons. 

**Q4.4 Describe how Point Acuity and Grating Acuity impact the design of fine details in a chart.** [Human Perception and Biological Factors] Point acuity is the smallest resolvable gap or dot; grating acuity is the finest resolvable stripe pattern. Both set a floor on line weight, marker size and text size: detail below that floor turns to grey mush. 

**Q4.5 How does the Fovea's concentration of photoreceptors affect how users scan a complex dashboard?** [Human Perception and Biological Factors] 

The fovea holds most of the cones but covers about two degrees of view, so only a small area is sharp at once. Scanning a dashboard costs many saccades, so group related items and use preattentive cues to cut fixations. 

**Q4.6 Analyze the brain's ability to reconstruct depth from 2D images using texture gradients.** [Human Perception and Biological Factors] 

Texture gradients give depth because the spacing and size of surface elements compress with distance. The brain inverts that compression into a slant, so a plane of dots can read as receding inside a flat image. 

**Q4.7 Explain how shading and cast shadows act as cues for perceiving object shape and position.** [Human Perception and Biological Factors] Shading reveals form: the pattern of light and dark across a surface tells the brain its curvature. Cast shadows reveal position, because a shadow anchors an object to the surface it falls on. Both matter in 3D views. 

**Q4.8 Describe Optical Flow and how the brain uses it to determine speed and direction.** [Human Perception and Biological Factors] 

Optical flow is the field of apparent motion across the retina as viewer or scene moves. Its direction and speed give heading, speed and time-to-contact, which is why animation reads motion so directly. 

**Q4.9 Differentiate between Lambertian Shading and Specular Highlights in terms of surface detail revelation.** [Human Perception and Biological Factors] 

Lambertian shading varies slowly with surface angle and shows overall form. Specular highlights are small and bright and mark material and fine curvature. Form needs diffuse shading, detail needs highlights. 

**Q4.10 Define Luminance, Brightness, and Lightness, explaining which can be physically measured versus perceived.** [Human Perception and Biological Factors] 

Luminance is the measurable physical light leaving a surface. Brightness is the perceived intensity, which depends on context. Lightness is perceived reflectance, how light or dark the surface seems to be. 

**Q4.11 Analyze the Checker Shadow Illusion to explain how the brain "discounts" shadows to infer surface properties.** [Human Perception and Biological Factors] 

Both squares have the same luminance, but the brain discounts the shadow over one and reports it as a lighter surface. It infers reflectance, not pixel value, which is why charts must not rely on absolute greys. 

**Q4.12 Explain the Difference of Gaussians (DoG) model and how it explains edge detection in the human visual system.** [Human Perception and Biological Factors] 

DoG subtracts a blurred copy of the image from a less blurred one, keeping places where intensity changes at a particular scale. It approximates the centre-surround receptive fields that make edges and blobs salient in early vision. 

**Q4.13 What is Lightness Constancy and how does the brain achieve it across varying illumination?** [Human Perception and Biological Factors] Lightness constancy is seeing an object's shade as stable while illumination changes. The brain compares the object with its surround and discounts the illuminant, so context, not the pixel value, sets the reading. 

**Q4.14 Discuss the 3:1 luminance contrast ratio recommendation for displaying text and fine details.** [Human Perception and Biological Factors] A 3:1 luminance contrast ratio between text and background keeps small text and fine lines legible, and is the practical floor for chart labels. Below it, text turns to texture, especially on projectors and phones. 

**Q4.15 Explain the significance of the 0.05 correction term in calculating the perceived contrast ratio.** [Human Perception and Biological Factors] Contrast ratio is (L1+0.05)/(L2+0.05). The 0.05 stops the ratio exploding near black and mimics the eye's response at low luminance, so the number tracks perceived difference at the dark end. 

**Q5.1 Define Cognitive Load and describe how unnecessary visual elements increase mental effort.** [Cognitive Load and Design Principles] Cognitive load is the mental effort a visual demands. Every gridline, border, gradient and icon spends attention the data needs, so clutter slows reading and delays the message. 

**Q5.2 State Edward Tufte's Data-Ink Ratio and provide the mathematical formula to calculate it.** [Cognitive Load and Design Principles] Data-ink ratio is the ink used to present data divided by the total ink of the graphic. Tufte's aim is to raise it by erasing non-data ink, without deleting the labels that make the data readable. 

**Q5.3 What is "Chart Junk"? List five common examples found in modern engineering reports.** [Cognitive Load and Design Principles] Chart junk is decoration that carries no data: heavy gridlines, 3D effects, drop shadows, gradients, decorative backgrounds, clip art and redundant labels. 

**Q5.4 Explain the Principle of Proportional Ink and why it is vital for graphical integrity.** [Cognitive Load and Design Principles] 

The visual size of an element must be proportional to the value it encodes, so the reader can compare by eye. Violating it makes an honest dataset produce a dishonest chart. 

**Q5.5 Why must the y-axis of a bar plot or area fill graph strictly start at zero?** [Cognitive Load and Design Principles] 

A bar encodes value by length from the baseline, so if the baseline is not zero the length no longer matches the value. Cutting the axis at 90 turns a 4% difference into a 67% visual gap. 

**Q5.6 † Explain why bars on a logarithmic scale violate the Principle of Proportional Ink and suggest a better alternative.** [Cognitive Load and Design Principles] 

On a log scale equal bar lengths are equal ratios, not equal amounts, so length stops tracking value. Use a dot plot or a line chart on log axes, and keep bars for linear amounts. 

**Q5.7 Contrast Signal vs. Noise in the context of labels, legends, and decorative icons.** [Cognitive Load and Design Principles] 

Signal is the mark carrying the value: the data point, line or bar. Noise is everything else: heavy gridlines, legends, decorative icons, duplicate labels. Keep signal at full contrast and push noise to light grey. 

**Q5.8 Describe the decluttering process for a standard line chart, identifying at least five specific modifications.** [Cognitive Load and Design Principles] 

Drop heavy gridlines to light grey or remove them, delete the chart border and background fill, remove redundant tick labels, label series directly instead of with a legend, mute the axes and grey the non-focus series, and cut the title to the finding. 

**Q5.9 Define Preattentive Attributes and explain how they leverage iconic memory.** [Cognitive Load and Design Principles] 

Preattentive attributes (colour hue, size, orientation, position, shape, motion, enclosure) are processed in a single glance before attention. One strong difference makes a target pop out; two competing differences force slow serial search. 

**Q5.10 Explain how visual hierarchy can be established using size, color, and position.** [Cognitive Load and Design Principles] 

Size sets what is seen first, colour saturation marks what matters, and position sets reading order. A title states the finding, the key series carries the strongest mark, and the axes stay quiet. 

**Q6.1 Define Gestalt psychology and explain the core idea that the brain perceives "organized wholes".** [Gestalt Principles] 

Gestalt psychology holds that the eye groups elements into wholes before conscious thought, so the pattern we see is more than the sum of the parts. Design works by controlling those groupings. 

**Q6.2 Explain the Principle of Proximity and its implications for organizing information on a UI.** [Gestalt Principles] 

Elements placed close together read as one group and a gap reads as a separation. On a UI, spacing binds a label to its field and a larger gap separates sections, with no lines needed. 

**Q6.3 Describe how the Principle of Similarity allows for pattern recognition across non-contiguous elements.** [Gestalt Principles] 

Elements sharing colour, shape or size are grouped even when far apart. That is how one colour carries one category across a scatter plot, and how a repeated marker means the same thing in every panel. 

**Q6.4 What is the Principle of Connectedness and why is it considered stronger than proximity or color for signaling relationships?** [Gestalt Principles] 

Connectedness groups elements joined by a line or shared edge, and it beats proximity or colour because the connection is explicit. That is why a line chart reads as one series and a link reads as one relationship. 

**Q6.5 Define Prägnanz and explain why it is considered the overarching law of Gestalt psychology.** [Gestalt Principles] 

Prägnanz is the law that the mind prefers the simplest, most regular interpretation of a scene. It is the umbrella over the other principles: they are the specific ways the brain reaches that simplest reading. 

**Q6.6 Explain the Principle of Continuity and how it guides the viewer's eye through a Sankey diagram.** [Gestalt Principles] 

Continuity follows smooth paths rather than broken ones. In a Sankey diagram the eye tracks one band through its bends and branches, so a flow is read as a single continuous path, not as separate segments. 

**Q6.7 Describe the Principle of Symmetry and why it is effective for comparative mirrored layouts.** [Gestalt Principles] 

Symmetry reads as balanced, so mirrored layouts invite comparison: two panels either side of a shared axis are seen as a pair and the differences between them stand out. 

**Q6.8 Analyze the Principle of Closure and how it can be used to simplify icons without losing recognition.** [Gestalt Principles] Closure fills gaps to see a complete shape. Icons can drop strokes and still be recognised, so a glyph can be simplified to a few edges and the eye completes the rest. 

**Q6.9 Explain the Principle of Common Region and compare it to proximity as a grouping tool.** [Gestalt Principles] 

Common region groups elements inside a shared boundary, which is stronger than proximity because the enclosure is explicit. Proximity needs careful spacing; a faint panel or tinted background groups at a glance. 

**Q6.10 Define Figure & Ground and list two design practices to ensure they are clearly distinguished.** [Gestalt Principles] 

Figure and ground separates the focal object from its background. Maximise contrast between data and background, and mute the grid and frame so the data reads as figure and the rest as ground. 

**Q6.11 Describe the Principle of Common Fate and provide an example of its application in animated dashboards.** [Gestalt Principles] Common fate groups elements that move together. In an animated dashboard, every view that answers one filter animates at the same moment and direction, so the viewer reads them as one coordinated change. 

**Q6.12 How can Common Fate override other grouping cues like color or proximity?** [Gestalt Principles] 

Motion is a stronger cue than static colour or spacing, so when a subset animates away from a group the eye regroups on motion even if colour and proximity say otherwise. 

**Q6.13 Identify which Gestalt principle explains why we follow Z-shape or F-shape layouts for scanning content.** [Gestalt Principles] Continuity, with similarity, explains the Z and F scan patterns: the eye follows the dominant horizontal lines and drops down the left edge. Put the most important content on those paths. 

**Q6.14 Discuss the "Boundary Effect" and how subtle containers can bind content more effectively than labels.** [Gestalt Principles] 

A subtle container, a faint panel or light border, binds content through common region, so the grouping is seen before any label is read. The label then only has to name the group. 

**Q6.15 Explain how nested regions can be used to show content hierarchy using Gestalt principles.** [Gestalt Principles] 

Nested regions apply common region recursively: an outer panel holds a section, inner panels hold facets, so containment encodes hierarchy. Depth of nesting reads as depth of structure without extra labels. 

**Q7.1 Identify the three channels of color when decomposed and describe what each channel conveys to the visual system.** [Color Principles and Functional Scales] 

Colour decomposes into hue (what colour it is), saturation (how pure) and luminance (how light). Hue and saturation separate categories; luminance carries magnitude, because the eye reads it as an ordered ramp. 

**Q7.2 Explain why luminance is more effective than hue for showing magnitude in ordered data.** [Color Principles and Functional Scales] Luminance varies monotonically and reads as ordered, so equal steps look like equal steps and the ramp can be inverted back to numbers. Hue has no intrinsic order and creates false boundaries. 

**Q7.3 What are the three core functional use cases of color in technical visualization?** [Color Principles and Functional Scales] 

Three uses: distinguish categories (qualitative), represent value on an ordered scale (sequential or diverging), and highlight the one or two marks that carry the story (accent). 

**Q7.4 Define Qualitative Color Scales and state the two strict design constraints they must satisfy.** [Color Principles and Functional Scales] Qualitative scales must give every category equivalent visual weight, with no hue louder than another, and imply no order, with no lightness progression that would read as a scale. 

**Q7.5 What does "equivalent visual weight" mean in the context of categorical palettes?** [Color Principles and Functional Scales] Equivalent visual weight means no category grabs the eye: hues are balanced in saturation and lightness, so attention spreads evenly across categories instead of being drawn to one arbitrarily. 

**Q7.6 Describe the Okabe Ito Scale and why it is the academic standard for accessible design.** [Color Principles and Functional Scales] Okabe and Ito is a nine-colour palette built to stay distinguishable under the common forms of colour blindness, with balanced weight. That is why papers and accessible charts use it as the default categorical set. 

**Q7.7 Contrast Sequential Scales with Diverging Scales, providing an engineering use case for each.** [Color Principles and Functional Scales] Sequential maps low to high with one monotonic ramp, for example defect rate by machine. Diverging maps deviation either side of a reference with two ramps and a neutral centre, for example profit and loss around zero. 

**Q7.8 Explain why a neutral midpoint is essential for a mathematically sound diverging scale.** [Color Principles and Functional Scales] 

A diverging scale claims a meaningful zero. A neutral, low-saturation midpoint marks that zero, and symmetric ramps each side make equal deviations look equally far from it. Without it the reader cannot see where data crosses the reference. 

**Q7.9 Describe the primary function of Accent Scales in technical storytelling.** [Color Principles and Functional Scales] 

Accent scales keep a drab, desaturated background and give strong saturation to the one or two marks that carry the message, so attention lands exactly where the story is. 

**Q7.10 List three methods for designing an accent color scale from standard qualitative palettes.** [Color Principles and Functional Scales] Start from a qualitative palette and keep two hues with the rest greyed; or desaturate every hue except one; or pair one saturated hue with a single contrast colour, such as dark grey against a bright accent. 

**Q7.11 Explain why the "Rainbow Scale" is considered mathematically flawed and "wrong" for technical data representation.** [Color Principles and Functional Scales] 

The rainbow is neither perceptually ordered nor uniform: equal data steps do not look equal, luminance rises and falls unpredictably, and false boundaries appear at hue transitions. Readers invent structure the data does not have. 

**Q7.12 Analyze the problem of non-monotonicity in lightness within a color spectrum.** [Color Principles and Functional Scales] 

In a rainbow, lightness rises and falls as hue changes, so two far-apart values can share a lightness and the ramp implies maxima at the bright bands. That non-monotonicity is what makes it unreadable as magnitude. 

**Q7.13 When is a segmented saturated rainbow considered a legitimate design choice?** [Color Principles and Functional Scales] 

It is legitimate for discrete, saturated categorical use, such as a segmented phase map where each band is a named class and no continuous ordering is implied. It is not legitimate as a continuous magnitude ramp. 

**Q7.14 Describe the "Rule of Thumb" for the number of discriminable color bins in a single figure.** [Color Principles and Functional Scales] Keep to about five to seven discriminable bins in one figure. Beyond that viewers cannot reliably tell adjacent colours apart and the legend stops doing its job. 

**Q7.15 Explain how color-coded text labels can eliminate the need for distant legends.** [Color Principles and Functional Scales] 

If the label text itself carries the mark's colour, the reader never travels to a legend and back. Direct labelling removes a memory step and a search, which is why it beats a distant legend. 

**Q8.1 Identify the five primary analytical tasks and the appropriate visualization technique for each.** [Statistical Tasks and Specific Chart Types] Five tasks: compare amounts (sorted bar or dot plot), see a distribution (histogram, density, box), part of whole (stacked bar, treemap), relationship (scatter), and change over time (line). 

**Q8.2 Explain when to use a Dot Plot as a cleaner alternative to a bar chart.** [Statistical Tasks and Specific Chart Types] 

A dot plot puts one dot per value on a shared baseline, so it compares many categories without a bar's ink and without the zero baseline a bar forces. Use it when values sit far from zero or categories are many. 

**Q8.3 Define a Histogram and explain the trade-offs between selecting bin widths that are too small versus too large.** [Statistical Tasks and Specific Chart Types] 

A histogram bins a continuous variable and counts observations per bin. Bins too wide hide structure and merge peaks; bins too narrow turn sampling noise into apparent spikes. The bin width is a claim about the data. 

**Q8.4 Describe Kernel Density Estimation (KDE) and the three steps involved in constructing a density curve.** [Statistical Tasks and Specific Chart Types] 

KDE places a small Gaussian kernel on every observation, sums them, and normalises so the area is 1. Three steps: choose the kernel, choose the bandwidth, sum and normalise the kernels into a curve. 

**Q8.5 What role does bandwidth play in KDE compared to bin width in histograms?** [Statistical Tasks and Specific Chart Types] 

Bandwidth is KDE's smoothing control exactly as bin width is the histogram's: small is wavy and noisy, large hides real features. It is the same bias-variance trade in different clothing. 

**Q8.6 Discuss the pitfalls of density plots, specifically concerning impossible data values (e.g., negative ages).** [Statistical Tasks and Specific Chart Types] 

A density curve spreads probability past the data's real bounds, so it can show negative ages or negative waiting times. The curve is a model, not the data: clip it, or use a histogram where bounds matter. 

**Q8.7 Contrast Pie Charts and Side-by-side Bar Charts for representing proportions.** [Statistical Tasks and Specific Chart Types] 

Pie charts work for a few parts of one whole and fail when slices are close in size or numerous, because angle is judged less accurately than length. Side-by-side bars compare proportions precisely and scale to many categories. 

**Q8.8 Explain the "common baseline" limitation of stacked bar charts.** [Statistical Tasks and Specific Chart Types] 

In a stacked bar only the bottom segment shares a common baseline; every segment above it starts at a different height. So inner segments can be compared within one bar, never across bars. 

**Q8.9 Describe a Treemap and explain why it is superior to a bar chart for hierarchical proportions.** [Statistical Tasks and Specific Chart Types] A treemap fills a rectangle with nested rectangles whose area is the value, so hierarchy and part-to-whole appear in one view and space is used efficiently. A bar chart flattens the hierarchy and spends space on labels. 

**Q8.10 Define a Violin Plot and identify the components (IQR, median, density) it represents.** [Statistical Tasks and Specific Chart Types] 

A violin plot is a mirrored density curve per category with the median and interquartile range marked inside. It shows the shape of the whole distribution, which a box plot hides. 

**Q9.1 Define the Correlation Coefficient (r) and explain what values of +1, 0, and -1 represent.** [Relationship Analysis and Time Series] 

r measures the strength and direction of a linear relationship, from -1 (perfect negative) through 0 (no linear relationship) to +1 (perfect positive). It says nothing about nonlinearity, and 0 does not mean independence. 

**Q9.2 What is a Correlogram and how does it represent correlation magnitude using both color and size?** [Relationship Analysis and Time Series] A correlogram is a grid of pairwise correlations, each cell coloured for sign and strength with the coefficient printed and sometimes sized by magnitude. It compresses many pairs into one view but hides shape and outliers. 

**Q9.3 Explain why a Scatter Plot Matrix is preferred over a bubble chart when analyzing many quantitative variables.** [Relationship Analysis and Time Series] 

A scatter plot matrix shows every pair as its own scatter plot, so shape, clusters and outliers stay visible. A bubble chart encodes one variable as area, which is judged less accurately and hides the pairwise structure. 

**Q9.4 Contrast a Scatter Plot with a Bubble Chart in terms of the number of variables they can encode.** [Relationship Analysis and Time Series] A scatter plot encodes two quantitative variables in position and adds a third through colour. A bubble chart adds a fourth through area, but area is read less accurately, so that fourth variable stays approximate. 

**Q9.5 Describe the unique structure time imposes on a dataset compared to standard X-Y relationships.** [Relationship Analysis and Time Series] Time is ordered and equally spaced, observations depend on their neighbours, and the series carries trend, seasonality and noise. So time goes on x, points are connected, and smoothing separates signal from noise. 

**Q9.6 Compare Line Graphs with markers versus pure Line Graphs regarding dataset density.** [Relationship Analysis and Time Series] Markers suit sparse data where each observation matters and exact values must be read. A pure line suits dense data where the trend is the message and markers would merge into a smear. 

**Q9.7 Explain the Moving Average smoothing technique and provide a sample calculation for a 3-day window.** [Relationship Analysis and Time Series] 

A moving average replaces each value with the mean of a window around it. For a 3-day window, day 4 becomes (day 3 + day 4 + day 5)/3, and the first and last points are lost. 

**Q9.8 Analyze the effect of window size on noise reduction versus responsiveness in moving averages.** [Relationship Analysis and Time Series] A wide window removes more noise but lags more and flattens real turning points; a narrow window tracks changes but leaves noise. The window is a choice about which features you are willing to lose. 

**Q9.9 Explain the concept of "Lag" in moving averages and differentiate between End-of-Window and Centered placement.** [Relationship Analysis and Time Series] 

Lag is the delay a moving average introduces, because each value is a mean of past points. End-of-window placement puts the average at the last point, maximising lag; centred placement removes the lag but loses both ends. 

**Q9.10 Describe LOESS (Locally Estimated Scatterplot Smoothing) and explain why it is smoother than moving averages.** [Relationship Analysis and Time Series] 

LOESS fits a local weighted regression around each point, weighting nearby observations more. It removes the lag and endpoint loss of a moving average and follows nonlinear shape, at higher computational cost. 

**Q9.11 What is a Spline, and how do knots affect the flexibility of the resulting curve?** [Relationship Analysis and Time Series] 

A spline is a piecewise polynomial joined at knots, fitted so the joins stay smooth. More knots means a more flexible, less smooth curve; fewer knots means a stiffer fit that misses real bends. 

**Q10.1 Contrast Bitmap (Raster) graphics with Vector graphics in terms of scalability and resolution independence.** [Graphics, Formats, and Workflow] 

Raster stores a grid of pixels at fixed resolution, so it pixelates when enlarged. Vector stores geometry and drawing instructions, so it rerenders sharply at any size. Charts and diagrams should be vectors; photos are rasters. 

**Q10.2 Explain why PDF and SVG are preferred for technical publications and reports.** [Graphics, Formats, and Workflow] 

PDF and SVG are vector formats, so text, lines and axes stay sharp at any zoom and in print. They also keep the chart reproducible and searchable, unlike a screenshot pasted into a report. 

**Q10.3 Differentiate between Lossless and Lossy compression and provide examples of each.** [Graphics, Formats, and Workflow] Lossless compression (PNG, TIFF, PDF) preserves every pixel exactly. Lossy compression (JPEG, or low-quality WebP) discards information to shrink the file, and the loss shows around sharp edges. 

**Q10.4 Why is JPEG considered a poor format for charts containing sharp edges and fine lines?** [Graphics, Formats, and Workflow] 

JPEG works in 8x8 blocks and discards high-frequency detail, which is exactly what a thin line or a text edge is. The result is ringing and blur around every sharp boundary. 

**Q10.5 Define Reproducibility and Repeatability in the context of data visualization software.** [Graphics, Formats, and Workflow] 

Reproducibility means someone else can regenerate the identical chart from the same data and code. Repeatability means the same analyst gets it again. Both need the chart to come from a script, not hand formatting. 

**Q10.6 Explain the principle of separating Content from Design and identify which elements belong to each category.** [Graphics, Formats, and Workflow] 

Content is the data, variables, axes, plot type and message. Design is colour, font, gridlines, theme and decoration. A theme change must never change what the data says. 

**Q10.7 Describe the concept of "Small Multiples" and why they are a robust alternative to complex stacked charts.** [Graphics, Formats, and Workflow] 

Small multiples repeat one chart type across facets with shared scales, so the eye compares panels positionally instead of decoding a stack. Each panel stays simple and the comparison is direct. 

**Q10.8 † What are Isotype Plots and how do they indication magnitude through repeated images?** [Graphics, Formats, and Workflow] Isotype plots repeat a unit symbol once per count, so magnitude is shown by counting identical icons. It is intuitive for a general audience but imprecise once values are large or fractional. 

**Q10.9 † Explain the "Generals" rule for choosing figure counts in casual content versus distinct technical stories.** [Graphics, Formats, and Workflow] 

The Generals' rule: few figures for casual content where one idea must land, and more distinct figures for a technical story where each claim needs its own evidence. Do not split one claim across many figures or cram several into one. 

120 questions · 5 marked † are not covered by the guide’s notes 

## **Unit 2 · Advanced Visualization and Storytelling** 

**Q1. Differentiate between static and interactive visualizations in terms of who controls the narrative sequence and cognitive framing, giving one example of each.** [Static versus interactive visualization] 

Static fixes the display, so the author controls sequence and framing and the message lands the same way every time. Interactive hands sequence to the reader, who explores. A printed report versus a linked dashboard. 

**Q2. Define a network (graph) in terms of nodes and links, and explain how a tree is a special case of a network.** [Networks and node-link diagrams] 

A network is a set of nodes plus a set of links between them. A tree is a connected network with no cycles, exactly one path between any two nodes, so it is a network with the strongest constraint on its links. 

**Q3. Explain the recursive construction process of the original ('slice-and-dice') treemap, stating one major advantage and one major limitation of this technique.** [Hierarchies, treemaps and saliency] 

Slice-and-dice splits the root rectangle alternately horizontal and vertical, then splits each child the same way, recursively. Advantage: simple and space-filling. Limitation: long thin slivers with extreme aspect ratios that area is badly judged in. 

**Q4. Explain what is meant by 'dimension' in the context of a dataset, using an example of a patient record with multiple measured attributes.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

A dimension is one measured attribute of an item: in a patient record, age, blood pressure, BMI, heart rate. Each is a separate variable, so the record is a point in a high-dimensional space. 

**Q5. Explain why location can be an important dimension in data visualization, and list three types of spatial patterns that maps can reveal.** [Geospatial data, feature importance and uncertainty] 

Location is a dimension with meaning: distance, adjacency and region membership all matter, and place is a natural index for joining datasets. Maps reveal clusters, gradients and spatial outliers that tables hide. 

**Q6. Explain why a visualization can successfully 'show data' without successfully communicating an insight.** [Storytelling with data] Showing is putting the data on screen; telling is saying what it means. A chart of a 3% dip shows the data but communicates nothing if the reader cannot tell whether 3% is a crisis or noise. The insight needs a claim. 

**Q7. List the key considerations of audience-centric visualization design, and explain the difference between designing for an expert audience versus a non-expert audience.** [Storytelling with data] 

Ask who the audience is, what they already know, what they must decide, and how they will read it. Experts want the data, method and uncertainty; non-experts want the finding, one comparison and the consequence. 

**Q8. A UI designer is optimizing a menu-selection button placed 18 cm from the current cursor position with an effective width of 2.5 cm. Given system constants a = 0.2 s and b = 0.15 s/bit, compute the predicted Movement Time using Fitts' Law.** [Static versus interactive visualization] 

ID = log2(18/2.5 + 1) = log2(8.2) = 3.04 bits, so MT = 0.2 + 0.15×3.04 = 0.66 s. The button is far and narrow, so the move costs two-thirds of a second. 

**Q9. Differentiate between topology-based and attribute-based network tasks, giving an example of a combination task that uses both.** [Networks and node-link diagrams] 

Topology tasks ask about structure: connectivity, centrality, communities, shortest path. Attribute tasks ask about node or link values. Combination: find the shortest path between two nodes, then compare the populations along it. 

**Q10. What is the 'aspect ratio problem' in treemap layouts, and how does the squarified treemap algorithm address it? State the tradeoff this introduces.** [Hierarchies, treemaps and saliency] 

Slivers are hard to compare by area and waste label space. Squarified layouts choose splits that keep rectangles near square. The trade-off is that the order and visual structure of the hierarchy are partly lost, and the algorithm is more complex. 

**Q11. Explain the 'curse of dimensionality,' describing how the data space grows as the number of dimensions increases.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

As dimensions grow, the volume of the space grows exponentially, so points spread out and every pair becomes almost equally far apart. Distance-based intuition fails and you need exponentially more data to fill the space. 

**Q12. Explain the map projection problem, and state why no single map projection can simultaneously preserve shape, area, distance, and direction.** [Geospatial data, feature importance and uncertainty] 

A sphere cannot be flattened without distortion, and preserving shape, area, distance and direction at once is mathematically impossible. Mercator keeps angles and inflates area; equal-area projections keep area and distort shape. 

**Q13. Describe the four layers of a data story (Data, Evidence, Narrative, Action), giving a one-line description of each.** [Storytelling with data] 

Data is what happened, evidence is why it is credible, narrative is why it matters and what to do, action is the decision requested. Four layers, each answering a different question for the audience. 

**Q14. Explain how the audience's goal (explore, compare, understand, decide) should influence visualization design choices.** [Storytelling with data] 

Explore needs interactive, dense, unannotated views. Compare needs shared axes and small multiples. Understand needs one clear message and structure. Decide needs the recommendation and its trade-off, not the exploration. 

**Q15. Distinguish between an epistemic action and a pragmatic action in interactive visual exploration, with one example of each.** [Static versus interactive visualization] 

Epistemic actions change what the analyst knows: filter, sort, zoom, query. Pragmatic actions change the view's physical state: pan, rotate, resize. Brushing a subset to test a hypothesis versus panning the canvas. 

**Q16. Explain the visual grammar of node-link diagrams, describing how closed shapes, connecting lines, node attributes, and edge attributes each encode information.** [Networks and node-link diagrams] 

Nodes are point marks, links are line marks. Closed shapes and containment show groups, connecting lines show relationships, node size, colour and label carry node attributes, link width and style carry edge attributes. 

**Q17. Explain why internal labeling is more practical in treemaps than in nested pie charts, and describe one challenge internal labeling faces in deep hierarchies.** [Hierarchies, treemaps and saliency] 

In a treemap every node is a rectangle, so a label can sit inside even a small one. Nested pie rings get thin with depth, so labels must go outside. The challenge in deep hierarchies is that leaves become too small for text, so elision and drill-down are needed. 

**Q18. For a dataset with p = 15 variables, compute the number of unique pairwise relationships using C(p,2) = p(p−1)/2, and explain the implication of this number for visual correlation analysis.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

C(15,2) = 15x14/2 = 105 pairwise relationships. Nobody can read 105 scatter plots, so the structure has to be summarised with a correlogram or a projection such as PCA. 

**Q19. Describe the three main layers used when building a geographic map (base, reference, data), and explain how too many layers can cause visual clutter.** [Geospatial data, feature importance and uncertainty] 

The base layer gives the geography, the reference layer adds boundaries, labels and graticules, the data layer carries the marks. Each layer adds ink, so past three or four the map becomes clutter and the data stops standing out. 

**Q20. Using the 'Magic of Story' example (revenue, costs, churn, acquisition), explain how narrative can change the meaning of an unchanged set of facts.** [Storytelling with data] 

Same four numbers, two stories: revenue up 8% with costs up 12% and churn rising reads as growth in one telling, and as margin erosion in another. Selection and framing set the meaning, not the numbers. 

**Q21. Explain how attention can be directed in a visualization using position, size, color, contrast, and text, and describe the three-level visual hierarchy (primary, secondary, tertiary) this supports.** [Hierarchies, treemaps and saliency] 

Position first, then size, then colour contrast, then text. Hierarchy: the title states the finding, the key mark carries the strongest contrast, and axes, units and other series stay quiet. The three levels are primary, secondary and tertiary. 

**Q22. Describe the three interlocking loops of the Human-Computer Navigation Control Loop and the timescale at which each operates.** [Static versus interactive visualization] 

Fastest is eye-hand coordination, needing sub-second updates to keep tracking stable. Middle is spatial navigation, where the mental map is built. Slowest is analytical problem solving, where hypotheses form and are tested. Delay in one breaks the one above. 

### **Q23. Which Gestalt principles make node-link diagrams intuitive to interpret? Explain briefly with reference to proximity,** 

**connectedness, and enclosure.** [Networks and node-link diagrams] 

Connectedness makes a line read as one relationship, proximity makes clusters read as communities, and enclosure, through a hull or shaded region, makes a group read as a group. Together they make an unlabelled diagram readable. 

**Q24. Compare treemaps, mosaic plots, and nested pie charts in terms of how each organizes rectangles/wedges and the type of data or question each is best suited to.** [Hierarchies, treemaps and saliency] 

Treemaps nest rectangles by area for hierarchy and size. Mosaic plots tile one rectangle by two categorical variables, so area is a contingency table. Nested pies use angle and radius. Treemap for part-to-whole with depth, mosaic for two-way association, pies only for one shallow level. 

**Q25. Explain why highly correlated variables are considered 'redundant information,' using a physical body-measurement example (height, weight, arm length, etc.).** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Height, weight and arm length all measure body size, so they move together and carry overlapping information. Redundant variables inflate the apparent dimensionality without adding knowledge, which is exactly what PCA collapses. 

**Q26. Explain the visual encoding used in a point map, listing two strengths and two limitations of this technique.** [Hierarchies, treemaps and saliency] 

A point map places a dot at each observation's coordinates. Strengths: exact location, no aggregation, good for sparse events. Limitations: overplotting hides density, and empty regions are indistinguishable from unobserved ones. 

**Q27. † Explain why storytelling in data visualization creates an ethical responsibility, listing three specific choices a storyteller makes that can influence interpretation.** [Storytelling with data] 

A story steers a decision, so the teller's choices carry responsibility. Three: what to include or omit, which comparison and baseline to use, and how to frame the scale or the title. 

**Q28. † Describe the five-step Strategic Highlighting process discussed in class.** [Static versus interactive visualization] 

State the one message, rank what supports it, pick the mark that carries it, mute everything else, then place the highlight where the eye already goes. One focus per view. 

**Q29. Explain why the performance penalty of machine lag scales non-linearly as interactive targets become smaller, and state the latency threshold recommended for real-time analytical interfaces.** [Static versus interactive visualization] 

Lag forces a correction cycle: the user overshoots, waits, corrects, and the mental map breaks. The penalty grows as targets shrink, because movement time rises while the correction repeats. Keep latency under about 100 ms. 

**Q30. List four design guidelines for creating readable node-link layouts, and explain why very dense networks eventually require alternative representations.** [Networks and node-link diagrams] 

Keep density low, minimise crossings, even out edge lengths, separate nodes, and keep the layout stable across redraws. Dense graphs exceed what node-link can show, so switch to an adjacency matrix or aggregate. 

**Q31. Explain why area is not perceived as precisely as linear distance, and discuss the implication of this limitation for interpreting a treemap.** [Hierarchies, treemaps and saliency] 

Area is a two-dimensional extent, and its exponent in Stevens' law is below one, so a rectangle twice the area does not look twice as big. In a treemap that means small differences must be labelled, not left to the eye. 

**Q32. Name three common dimension reduction techniques and briefly describe the purpose of each.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

PCA is a linear projection onto directions of maximum variance. t-SNE is nonlinear and preserves local neighbourhoods for cluster viewing. UMAP is nonlinear, builds a neighbour graph, keeps local and some global structure, and runs faster than t-SNE. 

**Q33. What is a symbol map, and how does it differ from a simple point map in the amount of information it can convey?** [Hierarchies, treemaps and saliency] 

A symbol map places a sized or coloured symbol per region or point, so it carries a value as well as a location. A point map carries only presence and position; the symbol map adds magnitude through size or colour. 

**Q34. Explain the 'Audience Is the Protagonist' principle, and describe how it changes the way a presenter should frame an analytical finding.** [Storytelling with data] 

The audience is the protagonist: the presentation is about their decision, not the analyst's method. Frame the finding as what it means for them and what they should do, not as the journey you took. 

**Q35. Explain what an annotation is in data visualization, the four questions annotations can help answer, and the four principles for designing effective annotations (proximity, conciseness, hierarchy, avoiding overload).** [Hierarchies, treemaps and saliency] 

An annotation is a label, note or callout attached to a mark. It answers what happened, where, why it matters and what to do. Principles: proximity to the target, a clear connector, a concise message, and no overlap with the data. 

**Q36. † List the four levels of the Drill-Down Epistemic Cost Hierarchy along with their approximate time costs, and state the associated interaction design rule.** [Static versus interactive visualization] 

Four levels, cheapest first: see (sub-second), select or filter (about a second), drill or navigate (seconds), recompute or re-query (tens of seconds to minutes). Design rule: keep the frequent question at the cheapest level. 

**Q37. List the criteria that should be minimized and maximized when designing a good node-link layout, and explain why many of these criteria conflict with one another.** [Networks and node-link diagrams] 

Minimise edge crossings, total edge length and the variance of edge length; maximise angular resolution at nodes, symmetry, and separation of unconnected nodes. They conflict because shortening edges pulls nodes together, raising crossings and lowering angular resolution. 

**Q38. What is a cushion map, and how does hierarchical shading help make the underlying tree structure more apparent?** [Hierarchies, treemaps and saliency] 

A cushion map shades each rectangle so parents read as raised surfaces and children as recessed, restoring the hierarchy a flat treemap loses. The shading is functional, not decorative: it encodes depth. 

**Q39. A dataset contains five values for a single variable: {3, 6, 9, 12, 15}. Compute the mean, the mean-centered values, and verify that the mean of the centered values is zero.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Mean = (3+6+9+12+15)/5 = 9. Centred values: -6, -3, 0, 3, 6. Their mean is zero, which is the check: centring always gives zero mean, which is why PCA works on centred data. 

**Q40. Explain the visual encoding scheme of a choropleth map, and describe the 'Choropleth Trap' involving counts versus rates.** [Geospatial data, feature importance and uncertainty] 

A choropleth fills predefined regions with colour by a value, so the reader compares areas. The trap is that counts grow with population, so a populous region looks bad for being populous. Map rates, or show counts and rates together. 

**Q41. What is the 'Big Idea' in constructing a data story, and how does it act as a filter for subsequent design choices? Give an example of a weak versus a strong Big Idea.** [Storytelling with data] 

The Big Idea is one sentence stating what the audience should know afterwards, and it filters every later choice of evidence, chart and word. Weak: quarterly sales analysis. Strong: sales grow, but nearly all growth sits in one region, which is a concentration risk. 

**Q42. † Define visual affordance in the context of data visualization, giving two examples of design elements that serve as affordances.** [Static versus interactive visualization] 

A visual affordance is a cue that signals what can be done: a slider handle says drag, a caret says expand, a greyed legend entry says toggle. The cue must match the real interaction. 

**Q43. Explain the focus-context problem in information visualization, and name three interaction models used to address it.** [Static versus interactive visualization] 

Focus plus context: the detail you need is larger than the screen, but its surroundings give it meaning. Models: overview plus detail, fisheye or distortion lenses, and multiple coordinated views. 

**Q44. Explain how a graph layout problem can be reformulated as an optimization problem using a weighted cost function combining multiple criteria.** [Networks and node-link diagrams] 

Score a layout by a weighted sum of the criteria (crossings, edge length, angular resolution, overlap) and search for the lowest cost. The weights encode what matters for the task, so different weights give different, defensible drawings. 

**Q45. Explain how a treemap can simultaneously use area, color, and luminance to encode multiple attributes of the same dataset.** 

[Hierarchies, treemaps and saliency] 

Area encodes the quantitative value, colour hue encodes a categorical attribute, and luminance encodes an ordered one. That is legitimate while each channel stays readable, which caps it at about three variables before the eye gives up. 

**Q46. Explain why standardization (scaling to unit variance) is necessary before performing PCA on variables measured in very different units, using an age-versus-income example.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

PCA maximises variance, so a variable with a large numeric spread dominates purely because of its units. Standardising to unit variance puts every variable on the same footing; with age in years and income in rupees, income would otherwise own PC1. 

**Q47. A health department records 8,000 hospitalizations in District X (population 2,000,000) and 6,000 hospitalizations in District Y (population 500,000). Compute the hospitalization rate per 100,000 people for each district, and explain why comparing the raw counts alone would be misleading.** [Geospatial data, feature importance and uncertainty] 

Rates: District X is 8,000/2,000,000 = 4 per 1,000; District Y is 6,000/500,000 = 12 per 1,000. Y has three times the rate on a smaller count, so raw counts would name the wrong district. 

**Q48. Describe the Opening-Challenge-Action-Resolution structure of a story arc as applied to a technical presentation.** [Storytelling with data] Opening: the current state. Challenge: the tension the data exposes. Action: the analysis or the option. Resolution: the recommendation and its consequence. It is a decision arc, not a report structure. 

### **Q49. Explain how alignment and proximity/whitespace can be used to indicate which visual elements in a chart or dashboard are** 

**related.** [Hierarchies, treemaps and saliency] 

Alignment puts elements on a shared edge or axis so they read as a row or column; whitespace separates groups. Both are proximity and common-region cues, and they let a dashboard be organised with no borders at all. 

**Q50. † Explain how geometric fisheye distortion works, including its recommended maximum scaling factor and one perceptual risk of the technique.** [Static versus interactive visualization] 

A fisheye magnifies the region around the cursor and compresses the periphery continuously. The usual cap is about five times magnification; beyond it the periphery distorts so much that position and the mental map are lost. 

### **Q51. Describe the force-directed placement algorithm (the springs-and-magnets physics model), and explain two strengths and two** 

**weaknesses of this technique.** [Networks and node-link diagrams] 

Links act as springs pulling connected nodes together while all nodes repel each other; iterate until the forces balance. Strengths: clusters emerge unasked, and it is easy to explain. Weaknesses: nondeterministic, stuck in local minima, unstable when the graph changes. 

**Q52. Explain drill-down and elision as interactive techniques for exploring a deeply nested treemap hierarchy.** [Hierarchies, treemaps and saliency] 

Drill-down expands one branch to show its children while the rest stays collapsed. Elision hides levels or small leaves and shows an aggregated remainder. Together they keep a deep hierarchy readable without losing the totals. 

**Q53. Explain the difference between sample standard deviation and population standard deviation, and state when each should be** 

**used.** [Geospatial data, feature importance and uncertainty] 

Population SD divides by n and describes the spread of the whole population. Sample SD divides by n-1 and corrects the downward bias when the mean is estimated from the sample. Use sample SD whenever the data is a sample. 

**Q54. What is a cartogram? Explain the trade-off it introduces between geographic fidelity and data magnitude.** [Geospatial data, feature importance and uncertainty] 

A cartogram resizes each region in proportion to a value instead of its land area. The trade-off: magnitude is shown honestly but geographic fidelity is destroyed, so familiar shapes and distances can no longer be read. 

**Q55. Compare a chronological narrative flow with a 'lead with the ending' narrative flow, stating when each approach is most useful.** [Storytelling with data] 

Chronological follows the order events happened, which suits an investigation where the reasoning must be followed. Leading with the ending states the conclusion first, which suits an executive audience that may leave after a minute. 

### **Q56. Explain the difference between a descriptive title and an interpretive title, and state the design implication of using an interpretive** 

**title.** [Storytelling with data] 

A descriptive title labels the chart: revenue by quarter. An interpretive title states the finding: revenue fell after the price rise. The interpretive title commits you to a claim, so the chart must support it and the axis must be honest. 

**Q57. † Describe the mechanics of rapid zooming (Google Earth-style navigation), including the recommended zoom scaling rate and the transition-speed threshold used to avoid visual search fatigue.** [Static versus interactive visualization] 

Zoom scales the view by a constant factor per step, about two times per second of interaction, with transitions under about a second so the eye tracks the change. Slower reads as a cut and loses spatial continuity. 

**Q58. What is a circular or arc layout for a network, and why is node ordering crucial to avoid excessive clutter in this type of layout?** [Networks and node-link diagrams] 

Nodes sit on a circle and links are chords. Ordering decides readability: connected nodes should sit next to each other, keeping chords short and crossings few. A bad order turns the diagram into a ball of lines. 

**Q59. † Explain the concept of a 'visual query,' and describe the three factors that determine how easily a target element can be found during visual search.** [Static versus interactive visualization] 

A visual query is a mental question turned into a search for a visual feature. Ease depends on the target's saliency, the number and similarity of distractors, and whether it is single-feature pop-out or a conjunction. 

### **Q60. Describe the six main stages involved in computing PCA, from centering the data to projecting observations onto the principal components.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Six stages: centre each variable, standardise when units differ, form the covariance or correlation matrix, take its eigenvalues and eigenvectors, order them by eigenvalue, and project the observations onto the leading components. 

**Q61. Distinguish between global and local feature importance in the context of a predictive model, and explain why encoding feature importance using length or position is generally preferable to using color intensity alone.** [Geospatial data, feature importance and uncertainty] Global importance summarises the whole model, local importance explains one prediction. Length and position are accurate channels, so sorted horizontal bars are read precisely and fit long feature names, whereas colour ramps are not. 

**Q62. Explain how the design of a data story should differ between a live spoken presentation and a written report.** [Storytelling with data] A live presentation carries less text, larger marks, one idea per slide, and the speaker supplies the argument. A written report must carry its own argument: more annotation, explicit method and caveats, because nobody is there to explain it. 

**Q63. † Describe the 'anatomy of an annotation' framework (Target, Connector, Message) and the recommended placement hierarchy, explaining how each component can fail and why minimizing annotation-target distance matters.** [Hierarchies, treemaps and saliency] 

Anatomy: the target is the mark, the connector a line or proximity, the message the words. Placement hierarchy: inside the target, beside it, then with a short connector, then in a legend or footnote as a last resort. Each step away costs the reader a search. 

**Q64. † What is an interactive magic lens? Explain how coordinated two-handed interfaces can improve productivity when using one.** [Static versus interactive visualization] 

A magic lens is a movable region that applies a different representation inside it, such as magnification or a detail view, while the rest stays in context. Two-handed control lets one hand position it and the other set its parameters, removing mode switches. 

**Q65. Consider an undirected network with edges P-Q, P-R, Q-R, R-S, S-T. Construct its adjacency matrix, and identify which node in the network is closest to acting as a hub.** [Networks and node-link diagrams] 

Adjacency matrix for P,Q,R,S,T: P 0,1,1,0,0; Q 1,0,1,0,0; R 1,1,0,1,0; S 0,0,1,0,1; T 0,0,0,1,0. Degrees are P2, Q2, R3, S2, T1, so R is the hub. 

**Q66. Explain the difference between preattentive/parallel search and non-preattentive/serial search, and describe why the number of distractors affects one but not the other.** [Hierarchies, treemaps and saliency] 

Preattentive features are found in parallel, so search time is flat as distractors grow. Conjunctions need serial scanning, so time rises with every distractor. That is why one strong feature pops out and two require hunting. 

**Q67. Explain what the eigenvector and eigenvalue of a covariance matrix represent in the context of PCA.** [Dimensionality reduction: PCA, t- SNE, UMAP] 

The eigenvector is the direction of a principal axis in the original variable space. Its eigenvalue is the variance of the data along that axis, so it measures how much information the component carries. 

**Q68. Explain the difference between 'feature importance' and 'feature effect,' using an example involving a nonlinear relationship.** [Networks and node-link diagrams] 

Node-link spreads nodes over the plane, so density varies and space is wasted; adding a node forces a new layout. A matrix fills its grid evenly, and adding a node is one new row and column, so the view stays stable and comparable. 

**Q69. Explain the Bing-Bang-Bongo framework for structuring repetition of a central message in a presentation.** [Storytelling with data] Bing-Bang-Bongo: say what you are going to say, say it, then say what you said. Repetition moves the message into memory: the opening frames it, the middle evidences it, the close fixes it. 

**Q70. † Explain why redundant encoding (e.g., color + shape) improves accessibility, and distinguish integral from separable visual dimensions in this context.** [Hierarchies, treemaps and saliency] 

Redundant encoding puts one variable on two channels, colour and shape, so a reader who cannot separate hues can still separate shapes. Integral dimensions fuse into one percept; separable dimensions stay readable apart, which is what redundancy needs. 

**Q71. Explain dynamic querying for non-spatial, multidimensional datasets, and state the approximate number of data points that can be effectively navigated using five or fewer range sliders.** [Static versus interactive visualization] 

Dynamic queries filter continuously as sliders move, so every intermediate state is visible. It works to roughly tens of thousands of items in one view; beyond that the redraw and the clutter defeat it and aggregation is needed. 

**Q72. Explain any three visual patterns that can be identified in a reordered adjacency matrix (e.g., diagonal block, bandwidth, star/hub, bipartite, clique), and state what each pattern indicates about the underlying network structure.** [Networks and node-link diagrams] A diagonal block is a cluster, an off-diagonal block links two clusters, a band is sequential structure, a full row or column is a hub, a filled diagonal block is a clique. Reordering rows and columns is what makes them appear. 

**Q73. † Explain redundant coding for visual search with an example, and state a situation in which this technique is particularly useful.** [Hierarchies, treemaps and saliency] 

Redundant coding uses two channels for one variable, such as colour plus shape for category. It helps when colour vision is impaired, when marks are small, or when a projector washes out hue. 

**Q74. A PCA computation on a 4-variable dataset yields eigenvalues λ1 = 9, λ2 = 3, λ3 = 2, λ4 = 1. Compute the percentage of variance explained by each principal component, and determine how many components must be retained to capture at least 80% of the total variance.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Total variance = 9+3+2+1 = 15, so the shares are 60%, 20%, 13.3% and 6.7%. Cumulative: 60, 80, 93.3, 100. Two components reach 80%, so the last two can be dropped. 

**Q75. Distinguish between standard deviation, standard error, and confidence interval, stating the specific question that each one answers.** [Geospatial data, feature importance and uncertainty] 

SD answers how spread out the observations are. SE answers how uncertain the estimated mean is, and shrinks with the square root of n. The confidence interval gives the range the true mean plausibly lies in. 

**Q76. Define horizontal logic and vertical logic in visual storytelling, and describe a simple test for checking each.** [Storytelling with data] Horizontal logic is continuity across slides: reading the titles alone should give the argument. Vertical logic is consistency within a slide: title, chart and annotation make the same point. Test by reading the titles, then checking one slide's parts agree. 

**Q77. Explain luminance contrast, and why two hues with similar luminance may not be visually distinguishable even if their colors differ, using an example of two foreground/background luminance pairs.** [Geospatial data, feature importance and uncertainty] Luminance contrast is the difference in lightness between two colours. Two hues can differ in hue but share luminance, so they collapse to the same grey in print or for a colour-blind reader. Check contrast, not just hue. 

**Q78. Using the example of an OECD regional dataset, explain how cross-view brushing across coordinated multiple views helps reveal multi-attribute correlations.** [Static versus interactive visualization] 

Brushing a subset in one view highlights the same records in the others, so a pattern in one attribute can be read against another. That is how correlation between attributes becomes visible without one crowded chart. 

**Q79. Compare the strengths of node-link diagrams versus adjacency matrices, and state which representation an empirical study favors for small versus large networks.** [Networks and node-link diagrams] 

Node-link shows paths and structure directly and reads well when sparse. The adjacency matrix scales to far more edges and makes clusters and hubs obvious, but path-finding is hard in it. Studies favour node-link for small graphs, matrices for large dense ones. 

**Q80. Distinguish between bottom-up and top-down visual attention processing, and explain how the two interact during a visual search task.** [Hierarchies, treemaps and saliency] 

Bottom-up processing is driven by the stimulus: saliency, colour, motion, contrast. Top-down is driven by the task and expectation, so you look where you expect the target. In a search they interact, since expectation can override saliency. 

**Q81. A centered observation is x = [3, 4], and the first principal component has the unit eigenvector v1 = [0.6, 0.8]. Using the projection formula z = x·v1, calculate the PC1 score of this observation.** [Dimensionality reduction: PCA, t-SNE, UMAP] z = 3(0.6) + 4(0.8) = 1.8 + 3.2 = 5.0. That number is the observation's coordinate on PC1, the projection of the point onto that axis. 

**Q82. The exam scores of 6 students are 14, 16, 15, 17, 16, 18. Compute the sample mean, the sample standard deviation, the standard error (SE ≈ SD/√n), and an approximate 95% confidence interval (mean ± 2×SE).** [Geospatial data, feature importance and uncertainty] Mean = 96/6 = 16. Squared deviations sum to 10, so s² = 10/5 = 2 and s = 1.41. SE = 1.41/2.45 = 0.58, so the 95% interval is 16 ± 1.15, roughly 14.8 to 17.2. 

**Q83. Explain reverse storyboarding as a technique for evaluating the coherence of a finished presentation.** [Storytelling with data] Reverse storyboarding: write the takeaway of every slide as a sentence, lay them in order and read the list. If the sequence does not argue, the deck does not argue, whatever each slide looks like. 

**Q84. Explain why grayscale should not be used to represent more than about 2-4 numerical values, referencing the approximate error rate discussed in the course.** [Hierarchies, treemaps and saliency] 

Greyscale has few reliably distinguishable steps. Beyond about three or four, readers misread the order and the error rate rises steeply, so use a designed colour ramp and keep grey for two or three levels. 

**Q85. † Define 'visual momentum,' and explain two design techniques that help preserve it across slide transitions or camera cuts.** [Storytelling with data] 

Visual momentum is the viewer's sense of continuous position across views. Keep layout and encoding consistent across transitions, and use animated transitions or overview markers to show where each new view sits. 

**Q86. What is NodeTrix, and how does it combine the strengths of node-link diagrams and adjacency matrices to visualize networks with distinct communities?** [Networks and node-link diagrams] 

NodeTrix draws dense communities as small adjacency matrices and the rest as node-link edges between them. Matrices stay readable inside clusters, node-link stays readable between them, which suits networks with distinct communities. 

**Q87. Explain why a conjunction search (e.g., finding a red square among red circles and black squares) is slower than a search based on a single feature.** [Hierarchies, treemaps and saliency] 

A conjunction needs two features matched at once, so the target cannot pop out and the eye checks items one by one. A single-feature search is parallel, so time barely changes as distractors are added. 

### **Q88. Explain why the sign of an eigenvector is arbitrary in PCA, and what this means for interpreting the resulting principal axes.** 

[Dimensionality reduction: PCA, t-SNE, UMAP] 

An eigenvector defines an axis, and the negative of a vector is the same axis. So the sign is arbitrary: PC1 scores can flip between runs, and only relative positions and the signs of loadings relative to each other mean anything. 

**Q89. † What is a deterministic construal error in the context of uncertainty visualization, and how do Hypothetical Outcome Plots (HOPs) attempt to address it?** [Geospatial data, feature importance and uncertainty] 

A deterministic construal error is reading one plotted value as the whole truth and ignoring the uncertainty behind it. HOPs address it by animating many plausible outcomes, so the viewer sees a distribution instead of a number. 

**Q90. Explain why simplifying a complex, multi-encoded bubble chart into a sorted bar chart can improve communication, using the flights-delay scenario discussed in class.** [Storytelling with data] 

A multi-encoded bubble chart makes the audience decode three channels to find the ranking. A sorted bar chart puts the ranking on position, so the same data answers which flights are worst in one glance. 

**Q91. List the three categories of the accessibility checklist (visual encoding, text & structure, perceptual robustness), giving one check from each.** [Storytelling with data] 

Visual encoding (contrast, not colour alone), text and structure (headings, alt text, reading order), perceptual robustness (legible small, works in greyscale). One check each: 4.5:1 contrast, real headings, readable at 50% zoom. 

**Q92. Explain degree-of-relevance highlighting in dense network diagrams, including why highlighted path lengths are typically limited to two or three links.** [Networks and node-link diagrams] 

Degree-of-relevance highlighting dims everything except the selected node and its neighbours, so local structure stands out in a dense drawing. Paths stay at two or three links because beyond that the highlight covers most of the graph and stops meaning anything. 

### **Q93. A law-enforcement analyst wants to visualize how a murder victim, a witness, and a suspect relate to a wider set of individuals.** 

**Recommend a suitable visualization technique for this scenario and justify your choice.** [Static versus interactive visualization] 

A node-link network: victim, witness and suspect as nodes, their relationships as labelled links, then expanded to the wider graph. It shows who connects to whom, which a table of names cannot. 

**Q94. † Differentiate integral and separable visual dimensions, using the ellipse width/height and circle color/size examples, and state the design implication for glyph design.** [Hierarchies, treemaps and saliency] 

Integral dimensions fuse: ellipse width and height read as one shape, so width alone cannot be judged. Separable dimensions, such as a circle's colour and size, are read independently, which is what glyph channels need. 

**Q95. Explain the fundamental conceptual difference between what PCA optimizes for and what t-SNE optimizes for.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

PCA optimises variance: it finds linear directions that keep the most spread. t-SNE optimises neighbourhood probability: it keeps nearby points near and pushes the rest away, so it preserves local clusters but not distances. 

**Q96. Explain the concept of a confidence band around a fitted trend line, and explain why the band can appear curved even for a straight-line model.** [Geospatial data, feature importance and uncertainty] 

A confidence band shows the range the fitted line plausibly occupies. It widens away from the centre of the data, where the estimate rests on less evidence, so a straight-line fit can still have a curved band. 

**Q97. Explain the principle of progressive complexity when introducing a complex multi-panel visualization to an audience.** [Storytelling with data] 

Progressive complexity introduces a multi-panel view one layer at a time: the frame, then the main comparison, then the detail panels. Each step is understood before the next arrives, so nobody parses the whole thing at once. 

**Q98. Explain the difference between 'data accuracy' and 'interpretive accuracy,' giving an example of a chart that is data-accurate but not interpretively accurate.** [Storytelling with data] 

Data accuracy means the numbers on screen are correct. Interpretive accuracy means the reader takes the correct meaning from them. Correct numbers on a truncated axis with no baseline are data-accurate and interpretively wrong. 

### **Q99. † Describe the Table Lens technique for interactive tabular data visualization, and explain why it can outperform traditional** 

**parallel coordinate plots for certain decision-making tasks.** [Static versus interactive visualization] 

Table Lens compresses rows into bars and lets columns be sorted, so thousands of rows fit one screen while values stay readable near the focus. It beats parallel coordinates because each row keeps a familiar horizontal reading and sorting is direct. 

**Q100. Explain why criteria such as minimizing edge crossings are described as NP-hard to optimize, and discuss the practical implication of this for very large real-world graphs.** [Networks and node-link diagrams] 

Minimising edge crossings is NP-hard, so no algorithm finds the optimum for large graphs in reasonable time. Practice uses heuristics that come close, so a drawing is good, not provably best, and large graphs need a different idiom. 

**Q101. Describe the four main steps of the t-SNE algorithm, from computing distance-based probabilities to iteratively adjusting the 2D layout.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Compute pairwise similarities in high dimension as Gaussian probabilities, define the same probabilities in the 2D map with a heavy-tailed distribution, minimise the divergence between the two by gradient descent, then iterate the layout. 

**Q102. Define what a dashboard is designed for, and list four types of information a monitoring dashboard typically displays.** [Geospatial data, feature importance and uncertainty] 

A dashboard is built for monitoring: a fixed set of current values checked repeatedly, not for open exploration. It shows KPIs against targets, trends over time, status and alerts, and breakdowns by category. 

**Q103. † What is an isotype graph, and how does it make a chart more memorable without sacrificing quantitative accuracy?** [Storytelling with data] 

An isotype graph repeats a unit symbol per count, so magnitude is counted rather than estimated and the pictogram makes it memorable. Accuracy holds while units are whole and degrades with fractions and large counts. 

**Q104. Explain the visualization pipeline (Data → Transformation → Visual Encoding → Perception → Interpretation), and describe how bias can enter this pipeline without any single value being incorrect.** [Storytelling with data] 

Data, transformation, visual encoding, perception, interpretation. Bias enters at each step: unrepresentative data, an aggregation that hides subgroups, a truncated scale, a colour ramp the eye misreads, and framing that implies causation. 

**Q105. Explain the role of the perplexity parameter in t-SNE, and describe the effect of using a very low versus a very high perplexity value.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Perplexity is the effective number of neighbours each point considers, roughly 5 to 50. Low values fragment the data into small clusters; high values merge clusters and blur local structure. 

**Q106. Explain the balance a dashboard must strike between information density and cognitive load, listing one risk of showing too little information and one risk of showing too much.** [Geospatial data, feature importance and uncertainty] 

A dashboard must show enough to answer its monitoring questions without demanding reading effort. Too little and the state is invisible; too much and the signals drown in clutter, so nothing stands out. 

**Q107. Explain why using the same chart type repeatedly across a presentation can hurt audience engagement, and describe the recommended alternative.** [Storytelling with data] 

One chart type repeated makes every slide look the same, attention drops, and each new claim looks like the last. Vary the form to fit the claim, bar for ranking, line for trend, map for place, and keep only the visual language consistent. 

**Q108. Explain why omitting uncertainty from a plotted estimate can change the meaning of a visualization and how it can change a decision, using the examples of an estimate reported as 72 vs. 72 ± 8, and two overlapping estimates such as 70 ± 5 and 74 ± 5.** [Geospatial data, feature importance and uncertainty] 

A bare estimate reads as exact, so a decision rests on a point that may be far off. Showing 70 ± 5 against 74 ± 5 makes the overlap obvious and turns a confident ranking into a tie. 

**Q109. List two strengths and two limitations of t-SNE as a dimensionality-reduction visualization technique.** [Dimensionality reduction: PCA, t- SNE, UMAP] 

Strengths: it reveals local cluster structure and handles nonlinear manifolds. Limitations: distances between clusters are not meaningful, the layout is stochastic, and perplexity changes the picture, so it is for exploration, not measurement. 

**Q110. Explain the concept of coordinated multiple views (CMV) and the mechanisms through which coordination can occur, and describe brushing and linking with an example.** [Static versus interactive visualization] 

Coordinated multiple views show the same data several ways and keep selection, filter and colour consistent across them. Brushing one view highlights the same records in the others, so multi-attribute structure appears. 

**Q111. Describe the six steps of the 'Complete Storytelling with Data Process,' from understanding context to telling the story.** [Storytelling with data] 

Understand the context, choose an effective display, eliminate clutter, focus attention, think like a designer, tell a story. Six steps from question to delivery, with the story last because it depends on everything before it. 

**Q112. Explain why the choice of axis scale is described as 'a communication decision,' using an example contrasting an absolute versus a relative difference.** [Storytelling with data] 

Axis choice changes the reading. An absolute difference of 2 on a 0-100 axis looks small; the same 2 on a 98-100 axis looks decisive. Relative framing, up 100%, can exaggerate a tiny base. Choose the scale honestly for the message. 

**Q113. Explain how UMAP constructs its low-dimensional embedding starting from a nearest-neighbor graph, and describe the effect of its n_neighbours and min_dist parameters.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

UMAP builds a weighted nearest-neighbour graph in high dimension, then lays out a low-dimensional graph that best matches it. n_neighbours sets how local the view is; min_dist sets how tightly points pack. 

**Q114. List the five categories of errors that can occur in AI-generated data narratives, and explain why fluent language produced by an AI system is not, by itself, evidence of analytical correctness.** [Storytelling with data] 

Five error types: wrong numbers or aggregation, wrong chart type, unsupported causal claims, missing uncertainty or context, and confident tone over weak evidence. Fluent language is not evidence, because an LLM writes plausible sentences whether or not the analysis holds. 

**Q115. Explain how aggregation into a single mean can hide structure in the underlying data, giving an example of two groups with the same mean but different distributions.** [Geospatial data, feature importance and uncertainty] 

An average collapses a distribution into one number. Two groups can both average 50, one tightly clustered and one bimodal at 10 and 90, and they need opposite decisions. Plot the distribution behind the mean. 

### **Q116. Construct a comparison of PCA, t-SNE, and UMAP in terms of linearity, ability to preserve local versus global structure, and typical** 

**use case.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

PCA is linear, preserves global structure, and is fast and interpretable. t-SNE is nonlinear, best at local structure, slow and stochastic. UMAP is nonlinear, keeps local and some global structure, and is faster. 

**Q117. Explain how selection and omission of data (e.g., choosing a particular time window) can affect a viewer's interpretation, even when all displayed values are numerically correct.** [Storytelling with data] 

Selecting a window, a subset or a baseline decides which trend the reader sees. The same series can look flat or collapsing depending on the start date, and every displayed value can still be correct. 

**Q118. Explain how dimensionality reduction techniques would be applied to visualize thousands of image embeddings in order to detect unusual or anomalous images, and describe one real-world application of dimensionality reduction in genomics or biological data analysis.** [Dimensionality reduction: PCA, t-SNE, UMAP] 

Embed the images with a pretrained model, project the embeddings with UMAP or t-SNE, then plot and look for isolated points and small tight clusters. Those are the unusual images, which are then inspected directly. 

**Q119. † Distinguish between descriptive, interpretive, and persuasive levels of annotation, giving one example sentence for each.** [Hierarchies, treemaps and saliency] 

Descriptive reports: revenue fell 12% in Q3. Interpretive explains: it fell because the largest account churned. Persuasive argues: act on retention now or the year is lost. The first informs, the second explains, the third argues. 

**Q120. † Describe the five questions used in an Ethical Visualization Audit (Data, Encoding, Scale, Uncertainty, Framing).** [Storytelling with data] 

Five questions: is the data representative, does the encoding match the data type, is the scale honest, is uncertainty shown, and does the framing claim more than the data supports? Each maps to a way a chart misleads without lying. 

120 questions · 18 marked † are not covered by the guide’s notes 

## **Unit 3 · Multimedia and Interactive Visualization** 

**Q1. Explain why multimedia visualization is described as 'transforming perceptually rich media into representations' rather than simply displaying media.** [Multimedia visualization: image, video and audio] 

Media is perceptually rich and high-dimensional: a frame holds millions of samples. Visualization replaces the raw samples with derived representations, timelines, keyframes, histograms, trajectories, so a human can interpret instead of watch. 

**Q2. Describe the stages of the multimedia visualization pipeline from raw multimedia to interpretation, giving one example output at each stage.** [Multimedia visualization: image, video and audio] 

Raw media (pixels, frames, samples) becomes encoding (intensity, motion, frequency), then visualization (image, timeline, spectrogram), then perception, then interpretation. Each stage outputs a more compact and more meaningful form. 

**Q3. Compare the primary structure and typical variables of image, video, audio and multimedia data.** [Multimedia visualization: image, video and audio] 

Image: a 2D grid of intensities, variables x, y, intensity. Video: the image plus time, so x, y, t. Audio: 1D amplitude over time plus frequency content. Multimedia: several of these aligned on a shared timeline. 

**Q4. Explain the three fundamental dimensions of multimedia data (spatial, temporal, spectral) and the question each dimension answers.** [Multimedia visualization: image, video and audio] 

Spatial: where, in the image plane. Temporal: when, over frames or samples. Spectral: at which frequency or wavelength, as in colour bands or audio spectra. Each answers a different question about the same recording. 

**Q5. Explain the statement 'the image itself is already a visualization of underlying measurements' and why secondary visualizations of image data are needed.** [Multimedia visualization: image, video and audio] 

An image is already a rendering: sensor measurements mapped to grey levels for the eye. It shows only intensity, so secondary visualizations (histograms, edge maps, spectra, timelines) expose properties the image itself cannot show. 

**Q6. Differentiate between spatial resolution, pixel density, display resolution and perceptual resolution.** [Multimedia visualization: image, video and audio] 

Spatial resolution is detail captured per unit of scene, set by the sensor. Pixel density is pixels per unit area. Display resolution is pixels the screen shows. Perceptual resolution is what the eye resolves at the viewing distance, and it caps the rest. 

**Q7. Compare raster and vector representations, explaining what happens to each when the image is scaled up.** [Multimedia visualization: image, video and audio] 

Raster stores pixels on a fixed grid, so scaling up interpolates and blurs or blocks. Vector stores geometry, so scaling re-renders it sharply at any size. Resolution independence belongs to the representation, not the file. 

**Q8. Explain the difference between intensity, luminance, brightness and lightness, and why early vision responds to differences rather than absolute levels.** [Multimedia visualization: image, video and audio] 

Intensity is the stored pixel value, luminance the physical light emitted, brightness the perceived intensity, lightness the perceived reflectance. Early vision responds to contrast and edges, not absolute levels, so equal values look different in different surrounds. 

**Q9. An RGB image of 1280 × 720 pixels uses 8 bits per channel. Compute its uncompressed storage in bytes and MB.** [Multimedia visualization: image, video and audio] 

1280 × 720 × 3 channels × 1 byte = 2,764,800 bytes, which is 2.64 MB at 1024² bytes per MB. 

**Q10. An image is reduced from 3000 × 2000 to 750 × 500 pixels. Compute the percentage of pixels that remain and removed.** [Multimedia visualization: image, video and audio] 

Original 3000 × 2000 = 6,000,000 pixels; new 750 × 500 = 375,000. That is 6.25% remaining and 93.75% removed, the 1/16 expected from halving both dimensions twice. 

**Q11. Compute the Michelson contrast for L_max = 220 and L_min = 55, and explain what contrast controls in an image.** [Multimedia visualization: image, video and audio] 

Michelson contrast = (220 − 55)/(220 + 55) = 165/275 = 0.60. Contrast controls how much detail is visible: low contrast hides edges and texture, high contrast reveals them but can clip. 

**Q12. Describe what different image-histogram shapes (left-skewed, narrow, bimodal, clipped) reveal about an image.** [Multimedia visualization: image, video and audio] 

Left-heavy means a dark image, right-heavy a bright one. Narrow means low contrast, wide means full dynamic range. Bimodal means two dominant populations, such as object and background. Piles at 0 or 255 mean clipping. 

**Q13. Explain why two completely different images can have the same histogram, and what this implies for image analysis.** [Multimedia visualization: image, video and audio] 

A histogram counts values and discards position, so a bright object on a dark ground and the same values scattered as noise give identical histograms. It diagnoses exposure and contrast, never spatial structure. 

**Q14. Explain why RGB channels are not perceptually equivalent, and how Ware's observation on chromatic channel resolution should guide design.** [Multimedia visualization: image, video and audio] 

The eye resolves luminance detail far better than chromatic detail, and the RGB channels differ in their luminance contribution. So design in luminance first: never encode a value on hue alone, and keep fine detail in lightness. 

### **Q15. Describe image-based feature visualization (edges, local contrast, orientation, salient regions) and the targeted questions each** 

**feature layer answers.** [Multimedia visualization: image, video and audio] 

Edges mark boundaries, local contrast marks texture and focus, orientation marks direction, saliency marks what draws the eye. Each layer answers its own question: where things end, how rough they are, which way they run, what stands out. 

**Q16. † Explain how thumbnail grids, contact sheets, image timelines and rapid serial visual presentation (RSVP) support browsing image collections; include the attentional blink.** [Multimedia visualization: image, video and audio] 

Thumbnail grids and contact sheets let many images be scanned in parallel, timelines add date and sequence, RSVP flashes images at a fixed rate to test rapid detection. The attentional blink caps how many are recognised in a burst. 

### **Q17. A 6-minute video is recorded at 24 fps. Compute the number of frames, the time of frame 2,400 and the interval between** 

**consecutive frames.** [Multimedia visualization: image, video and audio] 

6 minutes is 360 s, so 360 × 24 = 8,640 frames. Frame 2,400 sits at (2400−1)/24 = 99.96 s, about 1 min 40 s. The frame interval is 1/24 s, about 41.7 ms. 

### **Q18. Explain the correspondence problem in perceived motion and why a high frame rate alone is not sufficient for interpretable** 

**motion.** [Multimedia visualization: image, video and audio] 

The correspondence problem is deciding which element in frame n+1 is the same as in frame n. A high frame rate does not solve it: if displacement is large or the scene ambiguous, the eye matches the wrong pairs and sees false motion. 

**Q19. Compare uniform keyframe sampling with content-based keyframe selection, and describe how a video timeline with event markers supports temporal navigation.** [Multimedia visualization: image, video and audio] 

Uniform sampling takes keyframes at fixed intervals and misses events between them. Content-based selection takes frames where change is largest, so frames go where the action is, and event markers let the analyst jump to those moments. 

### **Q20. Explain how spectrograms differ from waveforms, how to read horizontal bands and vertical stripes, and how synchronized image-** 

**video-audio views support event analysis.** [Multimedia visualization: image, video and audio] 

A waveform plots amplitude over time; a spectrogram plots frequency against time with intensity as colour. Horizontal bands are steady tones, vertical stripes are transients or clicks. Synchronised views locate an event in all three at once. 

**Q21. Define scientific visualization and describe its pipeline from data to interpretation.** [Scientific visualization: scalar and vector fields] 

Scientific visualization renders data with spatial or physical structure so the scientist can see structure, trends and anomalies. Pipeline: simulation or measurement, derived quantities, mapping to colour and geometry, rendering, interpretation. 

**Q22. List typical sources and types of scientific data, and explain why scientific data is often multidimensional, using a fluid simulation (x, y, z, t, u, v, w, p, T) as the example.** [Scientific visualization: scalar and vector fields] 

Sources are simulations (CFD, weather, structural), sensors, scanners and experiments. A fluid simulation carries x, y, z, t plus u, v, w, p and T: nine variables, so no single simple chart can show it. 

**Q23. Explain why spatial structure matters in scientific data, using the example of spatially rearranged temperature values.** [Scientific visualization: scalar and vector fields] 

Structure is what makes a field meaningful: neighbours are related, so a gradient, vortex or shock is a spatial pattern. Shuffle the same values across space and every pattern disappears while the numbers stay identical. 

**Q24. Define a field and distinguish scalar, vector and tensor fields with one example of each.** [Scientific visualization: scalar and vector fields] 

A field assigns a value to every point in space. Scalar: one number per point, such as temperature. Vector: magnitude and direction, such as velocity. Tensor: a multi-component relation, such as stress or diffusion. 

**Q25. Explain the purpose of grids and spatial sampling, and the trade-off between too few and too many samples.** [Scientific visualization: scalar and vector fields] 

A grid samples a continuous field at discrete points so it can be stored and rendered. Too few samples alias real structure and smooth away peaks; too many cost storage, compute and render time for detail the eye cannot use. 

**Q26. Compare regular and irregular grids in terms of spacing, storage, indexing, flexibility and typical use.** [Scientific visualization: scalar and vector fields] 

Regular grids have fixed spacing, simple indexing and fast lookup, but waste samples where nothing changes. Irregular grids follow the geometry or physics, so they are efficient and flexible but need explicit connectivity and slower traversal. 

### **Q27. Temperatures of 15 °C and 27 °C are measured at x = 0 km and x = 8 km. Estimate the temperature at x = 6 km by linear** 

**interpolation and state the assumption involved.** [Scientific visualization: scalar and vector fields] 

T = 15 + (27−15)(6/8) = 15 + 9 = 24 °C. The assumption is that temperature varies linearly between the two samples, which holds only if nothing happens in between. 

**Q28. Explain why interpolation can make a visualization appear smooth without being physically accurate.** [Scientific visualization: scalar and vector fields] 

Interpolation invents values between samples from a rule, so the surface is smooth because the rule is smooth, not because the data is. Structure smaller than the sample spacing is gone, and the smooth picture hides that loss. 

**Q29. Compare sequential, diverging and categorical colour maps and state when each is appropriate for scalar fields.** [Scientific visualization: scalar and vector fields] 

Sequential maps low to high with one monotonic ramp for ordered values. Diverging puts two ramps around a meaningful midpoint, for values above and below a reference. Categorical uses distinct hues for classes with no order. 

**Q30. Explain the design considerations for colour maps and why rainbow colour maps can introduce patterns unrelated to the data.** [Scientific visualization: scalar and vector fields] 

Colour maps must be monotonic in luminance, perceptually uniform and colour-blind safe. The rainbow fails all three: lightness rises and falls, so equal steps look unequal and false bands appear at every hue change. 

**Q31. Describe the strengths, limitations and applications of heatmaps for 2-D scalar data.** [Scientific visualization: scalar and vector fields] 

Heatmaps render a 2D scalar field as colour on a grid. Strengths: dense, immediate pattern, good for gradients. Limitations: colour is read imprecisely, exact values need labels, and a bad colour map invents structure. 

**Q32. Define an isoline/isocontour, and explain how to interpret closely spaced, widely spaced, closed and nested contours.** [Scientific visualization: scalar and vector fields] 

An isoline joins points of equal value. Close spacing means a steep gradient, wide spacing a flat region, closed contours a peak or pit, and nested contours a hill or valley with values rising or falling inward. 

**Q33. Define an isosurface, explain what it reveals in a 3-D scalar field, and state its limitations.** [Volume visualization] 

An isosurface is the surface of constant value inside a volume, so it reveals the shape and extent of a structure at a chosen threshold. Limitations: it hides everything inside and outside, and the shape changes completely with the threshold. 

**Q34. Explain slicing and cross-section visualization, the axial/coronal/sagittal/oblique orientations, and the 3-D printing slicing case study.** [Volume visualization] 

Slicing cuts the volume with a plane: axial is horizontal, coronal front-to-back, sagittal side-to-side, oblique tilted. In 3D printing, slicing turns a solid model into per-layer contours for the printer to follow. 

**Q35. A 2-D velocity vector is V = (8, 6). Compute its magnitude and direction, and distinguish magnitude, orientation and direction with their visual encodings.** [Scientific visualization: scalar and vector fields] 

|V| = √(64+36) = 10, at atan2(6,8) = 36.9° above the x axis. Magnitude is glyph length, orientation glyph angle, direction an arrowhead; orientation alone cannot separate the two opposite directions. 

**Q36. Explain glyph-based visualization of vector fields, the common glyph encodings, and the glyph-density trade-off.** [Scientific visualization: scalar and vector fields] 

A glyph at each sample encodes the vector as length, angle, colour and shape. The trade-off: dense glyphs show the field but overlap into clutter, sparse glyphs are readable but miss local structure. 

**Q37. Explain how streamlines are defined, what they reveal, and how seed-point placement influences the visualization.** [Scientific visualization: scalar and vector fields] 

A streamline is the curve everywhere tangent to the field, traced from a seed point, so it shows the path a particle would follow. Seed placement decides what is seen: seeds inside a vortex show it, seeds elsewhere miss it. 

**Q38. Distinguish pathlines, streaklines, streamlines and streamtubes, and explain why they coincide only in steady flow.** [Scientific visualization: scalar and vector fields] 

A streamline is tangent to the field at an instant, a pathline is one particle's trajectory over time, a streakline joins particles that passed a point, a streamtube wraps a streamline in a surface. They coincide only in steady flow. 

**Q39. Define critical points and describe sources, sinks and saddles; explain how flow patterns (uniform, converging, diverging, rotational, saddle) are interpreted.** [Scientific visualization: scalar and vector fields] 

Critical points are where the field magnitude is zero. A source has flow leaving, a sink flow entering, a saddle has flow in along one axis and out along another. They organise the pattern, so uniform, converging, diverging, rotational and saddle flows are read from them. 

### **Q40. Compare scalar-field and vector-field visualization, and explain how 'data type + analytical task' determines the visualization** 

**method, with three examples.** [Scientific visualization: scalar and vector fields] 

A scalar field gives one value per point, shown with colour maps, isolines and isosurfaces. A vector field gives magnitude and direction, shown with glyphs, streamlines and texture. Temperature as colour, pressure as isolines, velocity as streamlines. 

**Q41. Define volume visualization and explain why a single 2-D projection can hide structures in volumetric data.** [Volume visualization] Volume visualization shows values throughout a 3D region. A single projection flattens it, so interior structures hide behind nearer ones and the reader cannot judge depth or separation. 

**Q42. Explain the representation V(x, y, z) → s and the typical volume visualization pipeline, with examples from medicine, science and engineering.** [Volume visualization] 

V(x,y,z) gives a value at every point. Pipeline: acquire, preprocess and segment, map values to colour and opacity, render by slicing, isosurface or DVR, then interpret. Medicine uses CT and MRI, science flow and climate, engineering stress and casting. 

**Q43. Compute the number of spatial samples in a 256 × 256 × 128 CT volume and its storage at 16 bits per voxel.** [Volume visualization] 256 × 256 × 128 = 8,388,608 voxels. At 16 bits each that is 16,777,216 bytes, 16 MB. 

**Q44. Differentiate between a pixel and a voxel, and explain why a voxel is 'not simply a visual cube'.** [Volume visualization] 

A pixel is a 2D picture element with a value; a voxel is a 3D sample with position and value but no visible surface. It is not a visual cube because its rendering, boundaries and neighbours are chosen by the visualization, not fixed by the sample. 

### **Q45. Explain how voxel dimensions determine spatial resolution, and the consequences of anisotropic voxels for display and** 

**measurement.** [Volume visualization] 

Voxel dimensions set spatial resolution: smaller voxels resolve finer structure. Anisotropic voxels, with spacing differing by axis, make measured distances and volumes wrong unless corrected, and make renderings look stretched. 

**Q46. Explain 3-D grids and the effect of increasing grid resolution on detail, storage, processing and rendering workload.** [Volume visualization] 

Higher grid resolution adds detail but multiplies storage cubically and raises processing and rendering cost, so the volume becomes slow to explore and may not fit in memory. 

**Q47. Explain volume slicing, its advantages, and its limitations for understanding 3-D structure.** [Volume visualization] 

Slicing shows one plane at full resolution, is fast, unambiguous for measurement, and is the clinical standard. It hides everything outside the plane, so 3D relationships and continuity must be inferred. 

**Q48. Describe the three orthogonal slice orientations and explain how multiplanar reconstruction (MPR) supports clinical review.** [Volume visualization] 

Axial is horizontal, coronal is the vertical front-back plane, sagittal the vertical side plane. MPR rebuilds any of them from the same volume, so the clinician moves through the anatomy in all three without a rescan. 

**Q49. Explain when oblique slices are needed and how they are computed from a regular volume.** [Volume visualization] 

Oblique slices are needed when the anatomy is not aligned to the scanner axes, such as a curved vessel or a tilted joint. They are computed by resampling along a rotated plane, which interpolates between voxels. 

**Q50. Define an isosurface in a volume and describe the isosurface-extraction pipeline, including the Marching Cubes idea.** [Volume visualization] 

An isosurface is the surface of constant value in a volume. Marching cubes visits each cell, classifies its corners against the threshold, and emits the triangles separating inside from outside, then stitches them into a surface. 

**Q51. Explain the advantages and limitations of isosurface extraction, with emphasis on threshold sensitivity.** [Volume visualization] Advantages: a familiar surface that can be shaded, rotated and measured. Limitations: the threshold is a choice that can hide real structure, thin or noisy features are lost, and the surface says nothing about values inside. 

**Q52. Compare direct volume rendering with isosurface rendering, stating when DVR should be preferred.** [Volume visualization] DVR accumulates colour and opacity along every ray, so interior structure, soft tissue and gradients all show. An isosurface shows one thresholded surface. Prefer DVR when boundaries are unclear or interiors matter, isosurface when the boundary is crisp. 

**Q53. Explain the ray-casting process step by step and why a final pixel does not correspond to a single voxel.** [Volume visualization] For each pixel a ray is cast through the volume, sampled at intervals, each sample mapped to colour and opacity, then composited front to back. The pixel is a weighted sum of many samples along the ray, not one voxel. 

**Q54. Define a transfer function T(s) → (C, α) and explain the separate roles of opacity mapping and colour mapping.** [Volume visualization] The transfer function maps each scalar value to a colour and an opacity. Opacity decides what is visible and what is transparent, so it controls which structures appear; colour decides how the visible parts are distinguished. 

**Q55. Write the front-to-back compositing equations and compute the result for two samples with α = 0.3 (red) and α = 0.6 (blue).** [Volume visualization] 

C = Σ Ci αi Π(1−αj) over earlier samples, and α = 1 − Π(1−αi). With α1 = 0.3 red then α2 = 0.6 blue: C = 0.3 red + 0.7×0.6 blue = 0.3 red + 0.42 blue, total opacity 0.72, so 28% background shows. 

**Q56. Explain early ray termination and why it saves more work for opaque transfer functions.** [Volume visualization] 

Once accumulated opacity reaches about 0.99 the pixel cannot change, so the ray can stop. Opaque transfer functions reach that point early, so they save the most work. 

**Q57. Discuss the five main challenges of volume rendering: occlusion, transfer-function selection, depth perception, computational cost and visual complexity.** [Volume visualization] 

Occlusion hides interior structure; the transfer function is hard to choose and changes the picture entirely; depth perception is weak in a flat projection; ray casting is expensive; and visual complexity makes the image hard to read. 

**Q58. Compare CT and MRI as sources of volumetric medical data, and list the visualization techniques used for each.** [Volume visualization] CT measures X-ray attenuation and shows bone brightly, so it suits isosurfaces and bone rendering. MRI measures tissue relaxation and shows soft tissue, so it suits DVR and segmentation. Both are sliced, MPR'd and volume rendered. 

**Q59. Explain medical image segmentation, how segmented regions can be visualized, and why 'segmentation creates regions; visualization decides how they are presented'.** [Volume visualization] 

Segmentation labels voxels by tissue or organ. Regions are then rendered as surfaces, as coloured volumes, or as overlays on slices. Segmentation decides what counts as a region; the visualization decides whether the reader can see and judge it. 

### **Q60. Describe how simulation data (weather, CFD, thermal, structural) is visualized, mapping each variable type to suitable techniques.** 

[Scientific visualization: scalar and vector fields] 

Scalars become colour maps and isosurfaces, vectors become glyphs and streamlines, tensors become ellipsoids. Weather uses colour maps and wind streamlines, CFD uses streamlines and vorticity, structural analysis uses stress colour maps. 

**Q61. Explain Munzner's three idiom families for arranging network data and the tasks each supports best.** [Graphs, networks and graph drawing] 

Three idiom families: node-link diagrams for topology and paths, adjacency matrices for dense graphs and clusters, and containment such as treemaps and icicles for hierarchies. Each fits a task, not a dataset type. 

**Q62. Define networks, trees and compound networks, and state the relationship between nodes and links in a tree.** [Graphs, networks and graph drawing] 

A network is nodes plus links; a tree is a connected acyclic network; a compound network groups nodes into containers that themselves connect. In a tree, n nodes carry exactly n−1 links. 

**Q63. † Explain the meaning of 'hops' as a network distance and why it can differ from distance on the screen.** [Graphs, networks and graph drawing] 

Hops are the number of edges on the shortest path between two nodes. Screen distance is geometric, so a far-drawn node can be one hop away and a near one several; only topology defines hops. 

**Q64. Distinguish directed and undirected graphs and explain how each appears in an adjacency matrix and in a node-link diagram.** [Graphs, networks and graph drawing] 

A directed graph has edges with a direction, undirected edges have none. A directed graph gives an asymmetric adjacency matrix, an undirected one a symmetric matrix, and node-link shows direction with arrowheads. 

**Q65. Explain how weighted networks are encoded in matrix views and in node-link views.** [Graphs, networks and graph drawing] 

In a matrix, weight is the cell's colour or the number printed in it. In node-link, weight is link width, colour or label. Cells compare weights precisely; link widths are estimated. 

**Q66. Describe the topology tasks that node-link diagrams support (paths, neighbours, bridge nodes) and the main graph-drawing objectives.** [Graphs, networks and graph drawing] 

Node-link supports path tracing, neighbour finding and bridge detection, which is why it suits topology tasks. Objectives: few crossings, even edge lengths, good angular resolution, symmetry and efficient use of space. 

**Q67. Explain edge crossings, link density and the 'hairball' effect, citing the empirical readability limit.** [Graphs, networks and graph drawing] Crossings are where two links overlap without sharing a node, which makes paths ambiguous. Link density is edges per node; past roughly three to four the drawing becomes a hairball, an unreadable mat of links. 

**Q68. Compare node-link and matrix views in terms of screen-space use and stability when a node is added.** [Graphs, networks and graph drawing] 

Node-link uses screen space unevenly and must be recomputed when a node arrives, so the layout shifts. A matrix adds one row and one column and everything else stays put, so it is stable and space-efficient at scale. 

**Q69. Describe the triangular vertical and radial tree layouts, and how each uses one spatial channel to encode depth.** [Graphs, networks and graph drawing] 

A triangular vertical tree puts depth on y and siblings along x, so depth reads as vertical distance. A radial tree puts depth on radius and siblings on angle, so depth reads as distance from the centre. 

**Q70. Explain layered layouts and how within-layer reordering (e.g. the barycenter heuristic) reduces edge crossings.** [Graphs, networks and graph drawing] Layered layouts assign nodes to layers by role, then order nodes within each layer. The barycenter heuristic orders each layer by the mean position of its neighbours in the previous layer, which shortens links and cuts crossings. 

### **Q71. Explain force-directed placement: the attractive and repulsive forces, the starting configuration and the iterative refinement.** 

[Graphs, networks and graph drawing] 

Attractive spring forces pull connected nodes together, repulsive forces push all nodes apart. The layout starts from a random or circular arrangement and iterates, moving nodes along the net force until it settles. 

### **Q72. Explain why force-directed layouts are nondeterministic and why this is a problem for spatial memory and dynamic networks.** 

[Graphs, networks and graph drawing] 

The result depends on the random start and iteration order, so two runs give different pictures. That breaks spatial memory, since remembered positions no longer hold, and makes dynamic networks jump on every update. 

**Q73. Discuss the advantages and limitations (scalability, brittleness, local minima) of force-directed layouts.** [Graphs, networks and graph drawing] Advantages: clusters emerge without being specified, the result is easy to explain, and it works on any graph. Limitations: it scales poorly past thousands of nodes, is brittle to small changes, and settles in local minima that misrepresent structure. 

### **Q74. Explain multilevel layout (e.g. sfdp) using coarsening and refinement of a compound network, and why it still fails for very large** 

**networks.** [Graphs, networks and graph drawing] 

Multilevel layout coarsens the graph by merging nodes, lays out the small graph, then refines back to full size, far faster than laying out the original. It still fails on very large graphs because rendering, not layout, becomes the limit. 

### **Q75. Explain adjacency matrix views as a derived table, their information density and scalability, and the importance of row/column** 

**ordering.** [Graphs, networks and graph drawing] 

A matrix is the adjacency table itself: rows and columns are nodes, cells are links. It is information-dense and scales to about a million cells, and row and column ordering decides whether clusters, hubs and bands appear. 

**Q76. Compare the costs and benefits of connection (node-link) and matrix idioms across six aspects, including their weak tasks.** [Graphs, networks and graph drawing] 

Connection idioms show paths and neighbours well but scale badly and are unstable. Matrix idioms scale, stay stable, and show clusters and hubs, but path-finding and following one node's links are hard. Their weak tasks mirror each other. 

**Q77. Explain treemaps as containment marks, the tasks they support well and poorly, and how they differ from connection marks for hierarchies.** [Graphs, networks and graph drawing] 

A treemap uses containment marks: nested areas, with area for size. It shows part-to-whole and leaf size well, and depth, structure between leaves and exact comparison poorly. Node-link trees show structure and depth at the cost of space. 

**Q78. A network has 500 nodes and 1,600 edges. Compute its link density, assess node-link readability, and state the maximum number of edges that keeps the density at 3.** [Graphs, networks and graph drawing] 

Density = 1,600/500 = 3.2 links per node, just inside the readable limit of 3 to 4. Holding density at 3 allows 500 × 3 = 1,500 edges. 

**Q79. A 1,000-node network has 120,000 edges. Assess whether a single matrix view fits within the scalability limit and compare with the node-link density ceiling.** [Graphs, networks and graph drawing] 

A 1,000 × 1,000 matrix is 1,000,000 cells, which fits the million-cell limit. Node-link density is 120 links per node, far past the 3 to 4 ceiling, so the matrix is the only usable view. 

**Q80. Describe the visualization pipeline stages (input, transformation, visual mapping, geometry generation, rendering/display, interaction) and the computational and display constraints that motivate aggregation and filtering.** [Interaction and visual analytics] Input data, transformation (filter, derive), visual mapping, geometry generation, rendering and display, then interaction. The costs are storage and preprocessing, compute for layout and rendering, and the interaction latency that decides whether exploration feels direct. 

**Q81. Explain why interactivity is the key advantage of visualization on a computer screen compared with paper.** [Interaction and visual analytics] 

Paper fixes one view; a screen can recompute it. Interactivity lets the analyst change the question and see the answer, which is what makes large and ill-defined problems tractable. 

**Q82. Describe Munzner's five options for handling visual complexity (derive, change, facet, reduce, embed) with an example of each.** [Interaction and visual analytics] 

Derive new data (aggregate), change the encoding, facet into multiple views, reduce by filtering, or embed focus within context. Each trades detail for clarity in a different way. 

**Q83. Explain the purposes of interaction and why comparing two simultaneously visible views is easier than comparing a view with one seen earlier.** [Interaction and visual analytics] 

Interaction exists to explore, compare, filter and get detail on demand. Two visible views are compared in one glance; a view seen earlier must be recalled, and memory for exact values is poor. 

**Q84. Explain why interactive visualization is a closed loop and why low latency is essential.** [Interaction and visual analytics] 

It is a closed loop: the analyst acts, the view updates, the analyst reads and acts again. Low latency keeps the loop tight; lag breaks the perception-action cycle and the mental map. 

**Q85. Define brushing and explain its origin and mechanism.** [Interaction and visual analytics] 

Brushing is dragging a selection over marks in a view, which highlights those items. It comes from direct manipulation: select by pointing rather than by typing a query. 

**Q86. Explain cross-view brushing and linked highlighting, and how they reveal correlations invisible in a single view.** [Interaction and visual analytics] 

A selection in one view highlights the same records in every linked view. That reveals correlation, because the subset high in one attribute can be read against its values in another, which no single view shows. 

**Q87. Describe the design choices for coordinated views in terms of encoding, data sharing and navigation, and the cost of juxtaposed views.** [Interaction and visual analytics] 

Choose which encodings are shared, whether views share the same data or subsets, and whether navigation is synchronised. Juxtaposed views cost screen space and eye travel, and too many views raise cognitive load. 

**Q88. An overview panel of 500 × 250 px shows 50 km × 25 km. Compute the scale, the area shown by a 1000 × 500 px detail panel at the same scale, and the zoom needed to show 2 km × 1 km in that panel.** [Interaction and visual analytics] 

500 px for 50 km is 10 px per km. A 1000 × 500 px panel at that scale shows 100 km × 50 km. Showing 2 km × 1 km in 1000 px needs 500 px per km, so 50× the overview's zoom. 

**Q89. Explain item filtering and attribute filtering, and why filtering is 'simple to describe but hard to make usable'.** [Interaction and visual analytics] 

Item filtering removes records by value; attribute filtering removes variables. Both are easy to describe, but the design is hard: the user must see what was removed, keep context, and avoid a filter state that hides the answer. 

**Q90. † Explain dynamic queries using FilmFinder as an example, including dual sliders, adaptive encoding and scented widgets.** [Interaction and visual analytics] 

FilmFinder put dual sliders on every attribute so the result set shrank live as limits moved. Adaptive encoding kept marks visible as counts changed, and scented widgets put a small summary in the control so a filter's effect was visible before use. 

### **Q91. A dynamic-query filter costs 5 µs per item. Compute the largest dataset that can be filtered within 0.1 s and the fraction of a** 

**2,000,000-item dataset that must be skipped to meet the budget.** [Interaction and visual analytics] 

0.1 s is 100,000 µs, so 100,000/5 = 20,000 items. Against 2,000,000 items that is 1%, so 99% must be skipped, which means pre-aggregating or indexing before the slider moves. 

**Q92. Explain selection and the different ways of highlighting selected items (colour, outline, size, motion), with the trade-offs of each.** [Interaction and visual analytics] 

Selection marks chosen items so they can be acted on. Highlight by colour (strong but conflicts with the encoding), outline (keeps the mark's own colour), size (visible but distorts comparison) or motion (strong but tiring). 

**Q93. Compare geometric zooming, panning and semantic zooming, and explain why zooming is effectively a form of filtering or aggregation.** [Interaction and visual analytics] 

Geometric zoom scales the same representation, panning moves the window, semantic zoom changes the representation so detail replaces summary. Zooming filters, because the viewport selects what is shown, and aggregates, because coarser views summarise. 

**Q94. † A semantic-zoom grid has 20 columns. Representations need ≥ 4 px (colour), ≥ 40 px (sparkline) and ≥ 120 px (full chart). Which representation is used at 1,000 px and 3,000 px, and what minimum width gives full charts?** [Interaction and visual analytics] 

At 1,000 px over 20 columns each gets 50 px, so sparklines. At 3,000 px each gets 150 px, so full charts. Full charts need 120 px per column, which is 2,400 px minimum. 

**Q95. Explain details-on-demand, tooltips and drill-down, and why tooltips are poor for building an overview.** [Interaction and visual analytics] Details on demand reveal extra values for one item, through tooltips, hover cards or drill-down. Tooltips are poor for overview because they show one item at a time and vanish on mouse-out, so nothing is compared and nothing persists. 

**Q96. Explain animated transitions and object constancy, including the findings of Heer and Robertson.** [Interaction and visual analytics] 

Animated transitions move marks between states so the viewer keeps track of which object is which, which is object constancy. Heer and Robertson found staged transitions improve graphical perception and tracking, at the cost of transition time. 

**Q97. Explain focus+context visualization, the DOI function with elision, and distortion techniques such as fisheye lenses; compute the fisheye magnification at d = 4 px for r = 12 px and m = 3×.** [Interaction and visual analytics] 

Focus plus context keeps the overview while magnifying a region. DOI with elision drops detail in the periphery. Fisheye: d' = m·d/((m−1)d/r + 1) = 12/((2×4/12)+1) = 7.2 px, so 1.8× local magnification. 

**Q98. Explain Shneiderman's mantra and how interaction sequences (with state and history) build on it.** [Interaction and visual analytics] Overview first, zoom and filter, then details on demand. A real sequence carries state and history: what was filtered, what was zoomed, and how to get back, so the analyst can retrace. 

**Q99. Define visual analytics, describe the Keim et al. pipeline, and explain the role of human-in-the-loop analysis; compute precision, recall and F1 for TP = 45, FP = 15, FN = 10.** [Interaction and visual analytics] 

Visual analytics combines automated analysis with interactive visualization for human judgement. Keim's pipeline: data, transformation, mining, model, visualization, with the human feeding back. Precision 45/60 = 0.75, recall 45/55 = 0.82, F1 = 0.78. 

**Q100. Explain the sensemaking loop (foraging and synthesis), information foraging theory and scented widgets, and describe iterative analytical reasoning in a visual-analytics workflow.** [Interaction and visual analytics] 

Sensemaking runs a foraging loop (find and filter information) and a synthesis loop (build and test a schema). Foraging theory says people follow information scent, and scented widgets expose it. Analysis is iterative because each answer changes the question. 

**Q101. Describe the four nested levels of Munzner's vis design model and the kind of question each level answers.** [Evaluation, dashboards and accessibility] 

Four levels: domain situation (who, what problem), data and task abstraction (what data, which task), encoding and interaction idiom (how), algorithm (how efficiently). Each answers a different question and each has its own validation. 

**Q102. Distinguish validation from verification, and explain why Munzner prefers the term validation.** [Evaluation, dashboards and accessibility] Verification asks whether the system was built right; validation asks whether it solves the real problem. Munzner prefers validation because a correct implementation can still be the wrong tool. 

**Q103. Explain the four threats to validity and how they correspond to the nested levels.** [Evaluation, dashboards and accessibility] 

Wrong domain problem, wrong abstraction, wrong idiom, wrong algorithm. Each maps to one nested level, and a mistake at an outer level cannot be fixed at an inner one. 

**Q104. Differentiate between immediate and downstream validation approaches, with examples at each level.** [Evaluation, dashboards and accessibility] 

Immediate validation checks the thing itself: heuristic evaluation of an idiom, complexity analysis of an algorithm. Downstream validation checks its effect on people and work: a lab study, a field study, adoption. 

**Q105. Explain how rapid prototyping (paper prototypes, Wizard-of-Oz) accelerates downstream validation.** [Evaluation, dashboards and accessibility] 

Paper prototypes and Wizard-of-Oz test a design before it is built, so downstream problems (wrong idiom, wrong task) surface cheaply, while a change is a redraw rather than a rewrite. 

**Q106. Explain domain validation, including field studies, contextual inquiry and adoption rate as evidence.** [Evaluation, dashboards and accessibility] 

Domain validation asks whether the tool helps real users in real work: field studies, contextual inquiry, and adoption rate as the evidence that it did. 

**Q107. Explain abstraction validation and why it requires target users doing their own real work.** [Evaluation, dashboards and accessibility] Abstraction validation asks whether the data and task abstraction match the real problem, which only target users doing their own work can reveal. A researcher's guess at the task is not evidence. 

**Q108. Explain idiom validation through heuristic evaluation and expert review, and the downstream methods at this level.** [Evaluation, dashboards and accessibility] 

Idiom validation uses heuristic evaluation and expert review against known principles. Downstream, a lab study measures whether the idiom is learnable and usable. 

**Q109. Explain algorithm validation through complexity analysis and benchmarks, and why algorithmic incorrectness is hard to establish.** [Evaluation, dashboards and accessibility] Algorithm validation uses complexity analysis and benchmarks. Incorrectness is hard to establish because many algorithms are approximate or heuristic, so there is no single right answer to compare against. 

**Q110. Compare qualitative and quantitative evaluation of visualizations, including quality metrics such as edge crossings.** [Evaluation, dashboards and accessibility] 

Qualitative evaluation explains why something works: observation, think-aloud, interviews. Quantitative measures how well: time, errors, accuracy, and quality metrics such as edge crossings or correlation read from the chart. 

**Q111. Describe the design of a controlled lab study and the quantitative and qualitative data it collects.** [Evaluation, dashboards and accessibility] 

A controlled lab study assigns participants to conditions, controls the task and environment, and measures time, errors, accuracy and satisfaction, plus think-aloud and interview data for the reasons behind them. 

**Q112. In a lab study with 30 participants, Idiom P has mean time 50 s with 6 errors and Idiom Q has 42 s with 15 errors. Compute the error rates and justify which idiom you would recommend for a safety-critical task.** [Evaluation, dashboards and accessibility] 

P has 6/30 = 20% errors, Q has 15/30 = 50%. Q is faster but fails half the time, so for a safety-critical task P wins: the seconds saved are not worth a wrong decision. 

**Q113. Compare lab studies and field studies, and explain the different nested levels they validate.** [Evaluation, dashboards and accessibility] Lab studies control conditions and measure performance, so they validate the idiom and the algorithm. Field studies observe real work in context, so they validate the abstraction and the domain problem. 

**Q114. Explain the role of usability testing, think-aloud protocols and cognitive walkthroughs, and why Andrews argues usability studies are not validation.** [Evaluation, dashboards and accessibility] 

Usability testing watches users on tasks, think-aloud captures their reasoning, cognitive walkthroughs step through a task from the user's goals. Andrews argues these find problems but do not show the visualization answers the real question, so they are not validation. 

**Q115. Explain interaction logging and eye tracking as evaluation data, and what they add beyond time and errors.** [Evaluation, dashboards and accessibility] 

Interaction logs record what was clicked, filtered and zoomed, so the analyst's real path is visible at scale. Eye tracking shows what was looked at and for how long, separating what was seen from what was inferred. 

**Q116. Explain what a mismatch in validation is and give two examples of mismatched claims and methods.** [Evaluation, dashboards and accessibility] 

A mismatch is a claim supported by a method that cannot test it. Claiming a tool helps real analysts from a 20-person lab study, or claiming an algorithm is better from a usability test. 

**Q117. Explain 'eyes beat memory', the limits of working memory and attention, and how they motivate overviews, linked views and persistent labels.** [Evaluation, dashboards and accessibility] 

Eyes beat memory: comparing two visible marks is easy, comparing a mark with a remembered one is not, since working memory holds about three or four items. That motivates overviews, linked views and persistent labels. 

**Q118. Explain visual clutter and interaction cost, and how they should influence the choice between navigation-based and overviewbased idioms.** [Evaluation, dashboards and accessibility] 

Visual clutter is ink that competes with the data; interaction cost is the effort of the steps needed for an answer. A cluttered single view pushes work into interaction; a clean overview with linked detail keeps it in perception. 

**Q119. Describe the dashboard design principles of visual hierarchy, KPI selection, layout and organization, visual consistency and interaction affordances, and compare monitoring and exploration dashboards.** [Evaluation, dashboards and accessibility] Hierarchy: the most important KPI is largest and top-left. KPI selection: few, decision-relevant, with a target. Layout: group by question. Consistency: the same encoding everywhere. Affordances: filters that look operable. 

**Q120. Explain colour accessibility, luminance contrast and redundant encoding; compute the contrast ratio for grey text g = 90 on white** 

**using L ≈ (g/255)^2.2 and evaluate it against Ware's guideline.** [Evaluation, dashboards and accessibility] 

L = (90/255)^2.2 = 0.3529^2.2 ≈ 0.101 and white is 1, so contrast = 1.05/0.151 ≈ 6.9:1. That clears 3:1 for large text and 4.5:1 for body text, and redundant encoding covers readers who cannot see the hue. 

120 questions · 4 marked † are not covered by the guide’s notes 

## **Unit 4 · AI-Assisted and Advanced Visualization** 

**Q1. Define an automated visualization system and explain what decisions it takes over from the analyst.** [Automated visualization and chart recommendation] 

An automated system takes data, and optionally a goal, and produces, ranks or refines chart designs itself, choosing fields, marks, channels and chart type. It takes over enumeration and rule-checking, not the judgement of what matters. 

**Q2. Explain Munzner's argument that the visualization design space is huge and most designs are ineffective, and how this motivates automated recommendation.** [Automated visualization and chart recommendation] 

The space is combinatorial: a few fields, channels and marks already give thousands of candidate specifications, and most are ineffective for a task. A recommender enumerates, filters illegal designs and ranks the rest, widening the user's consideration set. 

**Q3. Explain why a computer is needed in the loop (Munzner §1.3) and why a human must still remain in the loop (§1.2) when charts are generated automatically.** [Automated visualization and chart recommendation] 

A computer is needed because hand-drawing does not scale to millions of items that change (Munzner 1.3). A human stays in the loop because analysis problems are ill-specified, since nobody knows the question in advance (1.2), so perception and judgement cannot be delegated. 

**Q4. Trace the evolution of automated visualization from APT to LLM-based tools such as LIDA, stating the key idea of each system and the common thread among them.** [Automated visualization and chart recommendation] 

APT: rules for expressiveness and effectiveness. Show Me: hand-written rules from fields to chart type. Voyager: a faceted gallery. Draco: hard and soft constraints. VizML and DeepEye: learned from chart corpora. LIDA and LLM tools: a model writes chart code from a goal. Every system encodes design knowledge, so its quality is bounded by that knowledge. 

**Q5. Explain Ware's view of visualization as a cognitive tool and why an automated tool should rank charts by cognitive cost rather than by appearance.** [Automated visualization and chart recommendation] 

Ware treats visualization as a cognitive tool that extends working memory and perception. So an automated tool should prefer the chart the eye reads most accurately with least effort, measured by channel accuracy and cognitive cost, not by how impressive it looks. 

**Q6. Describe the Data → Visual Encoding → Chart Selection pipeline in terms of Munzner's What, Why and How.** [Automated visualization and chart recommendation] 

What: the data abstraction, which decides which channels are legal. Why: the task, which decides which chart answers it. How: the marks and channels, chosen so the most important attribute sits on the most effective channel. 

### **Q7. Classify the variables of Wilke's temperature dataset (Month, Day, Location, Station ID, Temperature) and explain the traps an** 

**automated tool must avoid when inferring types.** [Automated visualization and chart recommendation] 

Month is an ordered factor, Day a discrete number, Location an unordered factor, Station ID an unordered key that only looks numeric, Temperature continuous. Traps: plotting Station ID on a continuous axis, and sorting months alphabetically, which destroys the seasonal pattern. 

**Q8. Explain Wilke's notion of aesthetics and scales, including continuous versus discrete aesthetics and why scales must be one-to-one.** [Automated visualization and chart recommendation] 

Aesthetics are the visual properties a mark can take; a scale maps data values onto them. Continuous aesthetics (position, size, luminance) carry quantitative data, discrete ones (shape, dash) carry categories, and the mapping must be one-to-one so values can be read back. 

**Q9. Differentiate between marks and channels, and between identity and magnitude channels, giving examples of each.** [Automated visualization and chart recommendation] 

Marks are the geometric elements: points, lines, areas, links. Channels are their variable properties. Identity channels (shape, hue, spatial region) say what or where; magnitude channels (position, length, angle, area, luminance) say how much. 

**Q10. Explain the expressiveness and effectiveness principles and how an automated tool uses one as a filter and the other as a ranking.** [Automated visualization and chart recommendation] 

Expressiveness filters: the encoding must show all of, and only, the information in the attribute, so ordered data must look ordered and unordered data must not. Effectiveness ranks what survives, putting the most important attribute on the most accurate channel. 

### **Q11. Explain Munzner's channel-effectiveness ranking and its basis in Stevens' power law and the Cleveland-McGill experiments.** 

[Automated visualization and chart recommendation] 

Position on a common scale ranks first, then length, angle, area, and luminance or saturation lower; hue and shape rank last for quantitative data. The ranking rests on Stevens' power law (exponents below one for area) and Cleveland and McGill's accuracy experiments. 

**Q12. A recommender encodes sales as bubble area (Stevens exponent 0.7). Region Q sells 2.5 times as much as Region P. Compute how much bigger Q appears, and the area ratio needed for Q to look 2.5 times as big.** [Automated visualization and chart recommendation] Q looks 2.5^0.7 = 1.9 times as big, not 2.5, because area understates differences. For Q to look 2.5 times bigger the area must be 2.5^(1/0.7) = 3.7 times larger. 

**Q13. Five attributes with importance weights 5, 4, 3, 2 and 1 must be placed on channels ranked 1, 1, 2, 5 and 7. Using cost = Σ weight × rank, compute the cost of the greedy assignment and explain why expressiveness must be checked before costs are computed.** [Automated visualization and chart recommendation] 

Sorted assignment: 5×1 + 4×1 + 3×2 + 2×5 + 1×7 = 32. Expressiveness is checked first because a channel that cannot express the attribute, such as a continuous variable on shape, is illegal at any cost, so the cost function never sees it. 

### **Q14. Explain how rule-based systems such as APT and Tableau Show Me recommend charts, and state their main strengths and** 

**weaknesses.** [Automated visualization and chart recommendation] 

APT and Show Me apply hand-written rules from field types and counts to a chart type. Strength: transparent and predictable. Weakness: brittle, limited coverage, and no notion of task or of the data distribution. 

**Q15. Explain how Draco formalizes design knowledge as hard and soft constraints, and how changing soft-constraint weights changes the recommended chart.** [Automated visualization and chart recommendation] 

Draco encodes design knowledge as hard constraints (expressiveness: what is legal) and soft constraints (effectiveness preferences with weights). The best chart minimises total weighted violation, so raising the weight on a preference changes which chart wins. 

**Q16. Compare rule-based and ML-based recommenders (VizML, Data2Vis, DeepEye) in terms of knowledge source, training data,** 

**explainability and bias risk.** [Automated visualization and chart recommendation] 

Rule-based systems carry expert knowledge, need no training data, and are explainable, but cover only what was written. ML recommenders learn from chart corpora, generalise better, but inherit those corpora's biases and are harder to explain. 

**Q17. A recommender places the expert's chart at ranks 2, 1, not found, 1, 3, 1 and 2 on seven datasets. Compute Hit@1, Hit@3 and** 

**MRR, and explain what these numbers imply for interface design.** [Automated visualization and chart recommendation] Hit@1 = 3/7 = 0.43, Hit@3 = 6/7 = 0.86, MRR = 4.33/7 = 0.62. The right chart is almost always in the top three but rarely first, so the interface should show a short ranked gallery rather than one recommendation. 

**Q18. Explain task-and data-aware chart recommendation, using Munzner's observation that a tool well suited to one task can be poorly suited to another for the same data; compute the score of a line chart with data fit 0.8 and task fit 0.9 when score = 0.6 × task fit + 0.4 × data fit.** [Automated visualization and chart recommendation] 

Recommendation must condition on the task, not just the data: the same table suits a bar chart for comparison and a line chart for trend. Munzner's point is that idioms are effective relative to a task, so a data-only recommender cannot be right. 

**Q19. Define NL2Vis and describe its inputs and outputs, with examples of commercial and research systems.** [Natural language to visualization and conversational charting] 

NL2Vis maps a natural-language question to a visualization specification: input is the query plus a data schema, output a chart spec with fields, aggregation, filters and chart type. Examples are Power BI Q&A, Tableau Ask Data and LLM-based research tools. 

**Q20. Describe the parse → abstract → specify pipeline of an NL2Vis system with an example query.** [Natural language to visualization and conversational charting] 

Parse the sentence, abstract it into attributes, filters, aggregation and task, then specify marks, channels and chart type. 'Revenue by region in 2025' becomes group by region, filter year 2025, sum revenue, bar chart with region on x. 

### **Q21. Explain why natural-language queries should be translated into abstract tasks, using Munzner's epidemiologist and biologist** 

**example.** [Natural language to visualization and conversational charting] 

Because the same word describes different tasks in different domains: the epidemiologist's compare is across populations, the biologist's is across conditions. Translating to an abstract task makes the intent explicit and the chart choice checkable. 

**Q22. Explain Munzner's task vocabulary of actions and targets and map typical query words to each level.** [Natural language to visualization and conversational charting] 

Actions: discover, compare, summarize, locate, identify. Targets: trends, outliers, features, distributions, extremes, dependencies. So 'trend' is discover-trend, 'top 5' is identify-extreme, 'compare' is compare-features, 'distribution' is summarize-distribution. 

**Q23. Explain how cue words in a query ('over time', 'compare', 'top 5', 'distribution', 'related to', 'share of') map to abstract tasks and default chart types.** [Natural language to visualization and conversational charting] 

'Over time' is a trend, so a line chart. 'Compare' is a comparison across categories, so a bar chart. 'Top 5' is extremes, so a sorted bar. 'Distribution' is a histogram or density. 'Related to' is correlation, so a scatter. 'Share of' is composition, so a stacked bar or treemap. 

**Q24. Show how the query 'total revenue by product category for Q3' is parsed into attributes, filters, aggregation, task and a chart specification.** [Natural language to visualization and conversational charting] 

Attributes: product category, revenue, order date. Filter: Q3. Aggregation: sum of revenue. Task: compare amounts across categories. Spec: bar chart, category on x, summed revenue on y, filtered to Q3, sorted descending. 

**Q25. Compare rule/grammar-based, neural seq2seq and LLM-prompting families of NL2Vis parsers.** [Natural language to visualization and conversational charting] Grammar-based parsers map phrases with hand-written rules: precise but brittle. Neural seq2seq models learn query-to-spec mappings: robust to phrasing, but need training data and can emit invalid specs. LLM prompting handles free phrasing and multi-turn context, but needs schema grounding and validation. 

**Q26. Describe the types of ambiguity in natural-language visualization queries and the three strategies for handling them, with their trade-offs.** [Natural language to visualization and conversational charting] 

Ambiguity is lexical (unknown or misspelt field), syntactic (how modifiers attach) and semantic (which task is meant). Strategies: ask a clarifying question, choose the likely reading and show it for correction, or offer ranked alternatives. Asking is accurate but slow; guessing is fast but can be silently wrong. 

**Q27. A user types 'plot avg custmer age'. The columns are customer, costumer, consumer and currency. Using similarity = 1 − Levenshtein distance / max length and a threshold of 0.7, find which columns pass and which is matched.** [Natural language to visualization and conversational charting] 

Similarities: customer 0.875, costumer 0.75, consumer 0.625, currency 0.25. Two pass the 0.7 threshold, and the match is customer at 0.875. A near-tie should be shown to the user, not resolved silently. 

**Q28. Describe the architecture of a conversational visualization system and explain why the dialogue state is its key component.** [Natural language to visualization and conversational charting] 

A parser, a schema and data layer, a spec and chart generator, and a dialogue state holding the current chart, filters, aggregation and referents. The state is key because every follow-up is interpreted against it, not against the sentence alone. 

**Q29. Explain the kinds of follow-up turns (refine, elaborate, change aggregation, change view, drill down, compare, shift) and the state change each causes.** [Natural language to visualization and conversational charting] 

Refine tightens a filter, elaborate adds a field, change aggregation alters the measure, change view swaps the chart type, drill down adds a level, compare adds a series, shift changes the subject. Each mutates one part of the state and leaves the rest intact. 

**Q30. Explain ellipsis, anaphora and deixis in conversational visualization, and Evizeon's continue, retain and shift transitions.** [Natural language to visualization and conversational charting] 

Ellipsis omits words ('and by region?'), anaphora refers back ('its trend'), deixis points ('that one'). Evizeon's transitions are continue the current intent, retain it while changing a parameter, or shift to a new intent. 

### **Q31. A conversational assistant resolves each dependent follow-up correctly with probability 0.88. Compute the probability that a 5-** 

**turn session is fully correct and the number of turns after which success falls below 0.5.** [Natural language to visualization and conversational charting] 

0.88^5 = 0.53, so a five-turn session is fully correct about 53% of the time. Success falls below 0.5 at turn 6 (0.88^6 = 0.46), which is why assistants must show and allow correction of intermediate state. 

**Q32. Explain the prompting strategies used for text-to-chart generation with LLMs and what each helps with.** [Natural language to visualization and conversational charting] 

Give the schema and examples in the prompt, ask for a declarative spec rather than code, constrain output to the schema, and ask which fields were used. Each narrows the output space and makes errors detectable. 

**Q33. Explain the generate → execute → repair loop and why a chart that runs is not necessarily correct.** [Natural language to visualization and conversational charting] 

Generate a spec or code, execute it, and repair whatever error execution reports. A chart that runs can still be wrong: it may filter the wrong period, aggregate the wrong field or choose a misleading chart type, and none of those raise an error. 

**Q34. Explain why Vega-Lite specifications are safer than generated code, and describe the schema, field, type-channel and sanity checks used to validate them.** [Natural language to visualization and conversational charting] 

Vega-Lite is declarative, so generated output cannot execute arbitrary code and can be validated against a schema. Checks: schema validity, every field exists in the data, the type-channel pairing is legal, and sanity checks on ranges, row counts and aggregation. 

**Q35. An NL2Vis model is tested on 12 queries: 9 plot the correct data values, but 2 of those 9 use the wrong chart type, and the other 3 queries are wrong. Compute exact-match and execution accuracy and explain the difference.** [Natural language to visualization and conversational charting] 

Exact match = 7/12 = 0.58, execution accuracy = 9/12 = 0.75. Execution accuracy credits a chart whose values are right even when the type is wrong; exact match requires both, so it is stricter and lower. 

### **Q36. Describe the main failure modes of LLM-generated visualizations and explain, using Munzner's nested model, why abstractionlevel errors are the most costly; list the mitigations that keep humans in control, including conversational chart editing as minimal patches and Wilke's rules for titles.** [Natural language to visualization and conversational charting] 

Failure modes: wrong field, wrong filter, wrong aggregation, wrong chart type, invalid spec, and a fluent but unsupported narrative. Under Munzner's nested model abstraction errors are worst, because no encoding or algorithm can fix a chart that answers a different question. 

**Q37. Explain why LLMs are useful in exploratory data analysis and what they cannot contribute, with reference to Tukey and Munzner §1.2.** [LLM-assisted exploratory data analysis] 

LLMs are useful for suggesting what to look at, drafting code and summarising findings, since they carry broad knowledge of analysis patterns. They cannot establish that a pattern is real: they predict text rather than compute, so Tukey's loop still needs human verification. 

**Q38. Explain the 'compute first, then narrate' principle for data summarization using LLMs and give four reasons for it.** [LLM-assisted exploratory data analysis] 

Compute the statistic first, then write the narrative from the computed result. Four reasons: models do arithmetic unreliably, the numbers stay traceable, a wrong claim can be checked against the value, and the prose cannot drift from the data. 

**Q39. Describe the contents of an automated EDA report and explain how to move from an alert to a verification chart.** [LLM-assisted exploratory data analysis] 

An EDA report carries shape and types, missing values, distributions, outliers, correlations, target relationships and alerts. An alert becomes a verification chart by re-plotting the raw data at the right granularity and filters, which either confirms or kills it. 

**Q40. Explain how default choices such as histogram bin width and density bandwidth can lead an LLM to describe noise as a pattern.** [LLM-assisted exploratory data analysis] 

Bin width and bandwidth decide what counts as a bump. A narrow bin turns sampling noise into a spike, a wide one smooths a real mode away, so the same data can be narrated as a trend or as noise depending on a default nobody chose. 

**Q41. List the types of LLM-generated insights (trend, extreme, outlier, comparison, correlation, composition, distribution) with a template and typical chart for each.** [LLM-assisted exploratory data analysis] 

Trend: rose from A to B, line chart. Extreme: highest is Y at Z, sorted bar. Outlier: N points beyond the fence, scatter or box. Comparison: A exceeds B by d, grouped bar. Correlation: X and Y move together, scatter. Composition: X is p% of total, stacked bar. Distribution: values cluster at m, histogram. 

**Q42. Explain how typed insights are scored, de-duplicated and ordered into a narrative, and how decluttering and colour-linking (Knaflic Ch 3-4) make each claim verifiable.** [LLM-assisted exploratory data analysis] 

Insights are scored by effect size, statistical support and relevance, de-duplicated by overlapping fields and periods, then ordered strongest and most distinct first. Decluttering removes competing marks and colour-linking ties each annotation to its series, so each claim can be checked. 

**Q43. Explain the smooth → fit → test → describe procedure for automatic trend detection and why a trend over a short window can mislead.** [LLM-assisted exploratory data analysis] 

Smooth the series, fit a model to the smoothed signal, test whether the slope differs from zero, then describe direction and size. A short window can show a trend that is only noise or one seasonal phase, so the window length must be justified. 

**Q44. Compute Pearson's r for x = (2, 4, 6, 8) and y = (3, 5, 4, 8), and state what happens to r if x is converted from metres to centimetres.** [LLM-assisted exploratory data analysis] Mean x = 5, mean y = 5, Σ(x−)(y−ȳ) = 14, Σ(x−)² = 20, Σ(y−ȳ)² = 14, so r = 14/√280 = 0.84. Converting metres to centimetres rescales x byx̄� x̄� 100 and leaves r unchanged, because r is scale-free. 

**Q45. An AI assistant scans all pairs of 12 variables at p < 0.05 when no real correlations exist. Compute the number of pairs, the expected number of false findings and the Bonferroni threshold.** [LLM-assisted exploratory data analysis] 

C(12,2) = 66 pairs, so 66 × 0.05 = 3.3 false findings expected. The Bonferroni threshold is 0.05/66 = 0.00076. Without correction, scanning 12 variables will usually report something that is not there. 

**Q46. Explain how PCA and clustering are used to identify patterns automatically, and why a human must decide whether AI-proposed segments are meaningful.** [LLM-assisted exploratory data analysis] 

PCA projects correlated variables onto a few components and clustering groups similar items, so both surface structure without a hypothesis. The human decides whether a segment is real and useful, because both methods always return clusters, even in structureless data. 

**Q47. Explain the difference between generating and verifying hypotheses, the strengths and weaknesses of LLMs in each, and why a data problem should be ruled out first.** [LLM-assisted exploratory data analysis] 

Generating hypotheses is cheap for an LLM: it proposes many plausible patterns from broad knowledge. Verifying them needs computation and judgement, which it cannot supply. Rule out a data problem first, because most surprising findings are join, filter or unit errors. 

**Q48. Explain Simpson's paradox using a hospital example and the human safeguard against causal claims based on pooled data.** [LLMassisted exploratory data analysis] 

Pooled, treatment A can look better while losing in every severity subgroup, because the sicker patients went to A. The safeguard is to check the subgroup breakdown before making a causal claim, since the pooled comparison is confounded by who got which treatment. 

**Q49. Explain the three levels of natural-language interpretation (read the data, read between the data, read beyond the data) and Wilke's ugly, bad and wrong classification of AI statements, with examples.** [LLM-assisted exploratory data analysis] 

Reading the data is the values, between the data is the pattern and comparison, beyond the data is the claim about the world. Wilke's ugly, bad and wrong map onto these: ugly is clumsy design, bad is a misleading encoding, wrong is a claim the data cannot support. 

**Q50. Explain why Munzner argues that visualization should augment rather than replace the human, and describe the human-in-theloop cycle.** [LLM-assisted exploratory data analysis] 

Munzner argues visualization augments human cognition: the computer computes, the human perceives and judges, because analysis problems are ill-specified. The loop is: the human frames a question, the system computes and shows, the human interprets and reframes. 

**Q51. Explain how the level of automation should be chosen, and describe the forms of interactive refinement (reject, constrain, steer, adjust, pin).** [LLM-assisted exploratory data analysis] 

Automation follows how specific the task is: fully automatic for a well-defined repeatable chart, recommend-and-confirm for exploration. Refinement is interactive: reject a suggestion, constrain the space, steer by editing, adjust a parameter, or pin a choice. 

**Q52. Explain trust, verification and controllability in AI-assisted visualization, and the human-AI division of analytical responsibility.** [LLM-assisted exploratory data analysis] 

Trust must be calibrated: the analyst checks rather than believes, and the system shows its evidence and stays controllable so it can be overridden. The division is that the machine proposes and computes, the human decides and is accountable. 

**Q53. An AI reports 30 insights, of which 21 are verified correct; experts independently find 35 true insights. Compute precision, recall and F1, and the share of review time spent on wrong insights.** [AI-assisted pattern and anomaly visualization] 

Precision = 21/30 = 0.70, recall = 21/35 = 0.60, F1 = 0.65. Review time: 9 of the 30 insights are wrong, so 30% of the analyst's checking effort goes on rejecting them. 

**Q54. Distinguish validation from verification for AI-assisted analysis, and explain with the 'Q3 profit drop' case how an analyst accepts, corrects or rejects AI insights.** [AI-assisted pattern and anomaly visualization] 

Verification asks whether the system is built right, validation whether it answers the real question. In the Q3 profit drop case the analyst verifies the arithmetic and the filter, validates that the drop is not a mix shift, then accepts, corrects or rejects the claim. 

**Q55. Explain why AI-assisted pattern and anomaly visualization is needed and describe its pipeline from algorithm to human judgement.** [AI-assisted pattern and anomaly visualization] 

Detection produces more candidates than anyone can review, so the visualization ranks, contextualises and explains them. Pipeline: detect, score, rank, show in context, human judges, and the feedback tunes the detector. 

**Q56. Explain how Munzner's derive action turns AI output into attributes, and how anomaly scores, cluster IDs and flags should each be encoded.** [AI-assisted pattern and anomaly visualization] 

Derive turns model output into an attribute: an anomaly score, a cluster ID, a flag. Scores go on position or a sorted bar, cluster IDs on hue, flags on shape or outline with redundant encoding, never on a colour ramp. 

**Q57. Explain Munzner's targets (trends, outliers, features) and how Gestalt grouping principles help people see clusters.** [AI-assisted pattern and anomaly visualization] 

Targets are trends, outliers and features. Gestalt grouping does the work: proximity and common region group a cluster, similarity in colour holds a segment together, and connectedness links a point to its neighbours. 

**Q58. Explain how histogram bin width and density bandwidth affect what looks anomalous, and why the distribution of AI scores should be plotted before a cut-off is chosen.** [AI-assisted pattern and anomaly visualization] 

Bin width and bandwidth decide how many points look extreme, since narrow bins create spikes and wide ones hide them. The score distribution should be plotted before any threshold is set, because a cut-off on an unseen distribution is arbitrary. 

**Q59. Explain how scatterplots, correlograms and PCA reveal patterns and outliers, and the limitation of a single correlation coefficient.** [AI-assisted pattern and anomaly visualization] 

Scatterplots show pairwise shape and outliers, correlograms summarise many pairs as coefficients, and PCA shows the dominant structure across all variables. A single r hides nonlinearity, subgroups and outliers, so it cannot stand alone. 

**Q60. Explain automated trend detection by fitting a model and examining residuals, and how k-means clustering works.** [AI-assisted pattern and anomaly visualization] 

Trend detection fits a model, a line or a seasonal decomposition, and examines the residuals: the trend is real if the residuals look like noise and the slope is significant. K-means assigns each point to the nearest of k centroids and iterates until assignments stop changing. 

**Q61. Compare k-means, density-based (DBSCAN) and hierarchical clustering, and explain how detected clusters should be shown honestly.** [AI-assisted pattern and anomaly visualization] 

K-means needs k, assumes round clusters, and is fast. DBSCAN finds arbitrary shapes and marks outliers as noise without k. Hierarchical builds a tree of merges, so any k can be read off. Show clusters with consistent colour, a label and the points, not just a hull. 

**Q62. For the response times 21, 23, 22, 24, 20, 22, 23, 21, 22, 60 ms, decide whether 60 is flagged by the |z| > 3 rule and by the 1.5 × IQR rule, and explain the difference.** [AI-assisted pattern and anomaly visualization] 

Mean 25.8, SD 12.07, so z(60) = 2.83, which does not exceed 3: the outlier inflates the SD that judges it, which is masking. IQR: Q1 = 21, Q3 = 23, IQR = 2, fence = 26, so 60 is flagged. The IQR rule is the robust one. 

**Q63. Compare the z-score, IQR, distance/density, isolation and reconstruction families of anomaly detectors.** [AI-assisted pattern and anomaly visualization] 

Z-score: distance in SDs from the mean, assumes a normal shape. IQR: rank-based and robust. Distance and density: local neighbourhood, finds local outliers. Isolation: how few splits isolate a point. Reconstruction: an autoencoder's error. Each has a different notion of unusual. 

**Q64. Distinguish supervised, semi-supervised and unsupervised anomaly detection, and explain the role of scores and thresholds.** [AIassisted pattern and anomaly visualization] Supervised detection learns from labelled anomalies, semi-supervised from normal data only, unsupervised from the data's own structure. The score measures unusualness continuously; the threshold is the decision, and it sets the precision-recall trade. 

**Q65. Distinguish point, contextual and collective anomalies and explain how each should be visualized.** [AI-assisted pattern and anomaly visualization] 

Point anomalies are single unusual values, shown in a scatter or box. Contextual anomalies are unusual given context, such as a night-time temperature, shown against the context variable. Collective anomalies are unusual groups, such as a burst, shown on a timeline with the group marked. 

**Q66. Explain Ware's guidelines for visual pop-out (G5.6-G5.9) and compare hue, size, shape, outline, motion and position as highlighting channels.** [AI-assisted pattern and anomaly visualization] 

Pop-out needs one strong feature difference; conjunctions need serial search. Hue pops but fails colour-blind readers, size pops but distorts the encoding, shape pops weakly, outline preserves the mark, motion pops hardest but tires, position is strongest but competes with the encoding. 

**Q67. Explain automated pattern annotation and reason codes, and Wilke's guidance that a title should state the point.** [AI-assisted pattern and anomaly visualization] 

Pattern annotation labels a detected pattern on the chart with a reason code: which rule fired, on which fields. Wilke's guidance is that the title states the point, so the annotation says what was found, not just that something was. 

**Q68. Describe how a human reviews a queue of AI-detected anomalies and what the reviewer needs (context, details on demand, linked views, actions).** [AI-assisted pattern and anomaly visualization] 

The reviewer needs the anomaly in context, the record and the rule behind it, the same case in other views, and an action: confirm, dismiss, escalate. Without those, every case costs a search. 

**Q69. Explain false positives, false negatives and the confusion matrix, and how the alert threshold trades one against the other.** [AIassisted pattern and anomaly visualization] 

A false positive is a normal event flagged, a false negative a real anomaly missed. The confusion matrix counts TP, FP, FN, TN. Raising the threshold cuts false positives and raises false negatives, so the threshold is a choice about which error costs more. 

**Q70. Of 5,000 events, 100 are true anomalies. A detector flags 120 events, 75 of them real. Compute precision, recall, F1 and accuracy, and the accuracy of a detector that flags nothing.** [AI-assisted pattern and anomaly visualization] TP = 75, FP = 45, FN = 25, TN = 4,855. Precision = 0.625, recall = 0.75, F1 = 0.68, accuracy = 4,930/5,000 = 0.986. A detector that flags nothing scores 0.98 accuracy while catching nothing, which is why accuracy is useless here. 

**Q71. Anomalies are 0.2% of 50,000 events. A detector catches 90% of them and falsely flags 1% of normal events. Compute the fraction** 

**of alerts that are real and explain the base-rate problem.** [AI-assisted pattern and anomaly visualization] 

100 anomalies, 90 caught; of 49,900 normal events 499 are flagged. So 90/589 = 15% of alerts are real. The base rate is so low that a 1% false-positive rate swamps a 90% hit rate, so the queue is mostly noise. 

**Q72. Explain uncertainty in algorithmic findings and why a flag near the threshold should not look like a flag far beyond it; include error bars, confidence bands, hypothetical outcome plots and frequency framing.** [AI-assisted pattern and anomaly visualization] 

A flag is a probability, not a fact, so one just over the line should look weak and one far over should look strong. Error bars, confidence bands, HOPs and graded colour or opacity carry that, so a marginal case is not overstated. 

**Q73. A baseline has mean 200 and standard deviation 15 from n = 36 readings; a new reading is 236. Judge it using the SD and, wrongly, using the SE.** [AI-assisted pattern and anomaly visualization] 

Using the SD: (236−200)/15 = 2.4 SD, unusual but not extreme. Using the SE (15/6 = 2.5) gives 14.4, which is wrong: the SE describes the uncertainty of a mean of 36 readings, not the spread of a single reading. 

**Q74. Explain saliency, inattentional blindness and why too many highlights lose their power; describe graded emphasis scaled to** 

**confidence and how to avoid visual overemphasis of algorithmic findings.** [AI-assisted pattern and anomaly visualization] 

Saliency draws the eye, and inattentional blindness means anything not salient is not seen, so too many highlights means nothing is highlighted. Grade emphasis to confidence with colour, opacity or size, and keep one highlight per view. 

**Q75. Describe the components of a well-designed anomaly review view.** [AI-assisted pattern and anomaly visualization] 

It needs a ranked queue, the anomaly in context, the reason code, a confidence display, filters for review state, linked detail, and one-click confirm or dismiss that records the decision. 

**Q76. Describe the types of output a trained ML model produces and the typical visualization for each.** [Visualizing machine learning outputs and uncertainty] 

A model outputs predictions, class probabilities, residuals, feature importances and metrics. Each has its idiom: predictions against actuals as a scatter, probabilities as a ranked strip or heatmap, residuals as a residual plot, importance as a sorted bar. 

**Q77. Explain how predicted values of a regression model should be visualized against actual values and how bias is detected.** [Visualizing machine learning outputs and uncertainty] 

Plot predicted against actual with the 45-degree line: points on the line are unbiased, a curved band is systematic error, and a cluster below the line at high values means over-prediction. Colour or plot residuals to expose the structure. 

**Q78. Explain why the top-1 label hides information and how class probabilities for one case and for many cases should be visualized.** [Visualizing machine learning outputs and uncertainty] 

Top-1 hides the margin: 0.34 against 0.33 is not a confident answer. For one case show the full probability vector as a sorted bar; for many cases show a heatmap of probabilities by case, so uncertainty patterns across the batch appear. 

**Q79. Explain the confidence measures maximum probability, margin, entropy, ensemble agreement and interval width.** [Visualizing machine learning outputs and uncertainty] 

Maximum probability is the top score. Margin is top minus second. Entropy summarises the spread of the vector. Ensemble agreement counts how many models agree. Interval width is the range of a predicted interval. All are confidence measures, none is calibration. 

**Q80. Distinguish a confidence score from a calibrated probability, and a confidence interval from a credible interval.** [Visualizing machine learning outputs and uncertainty] 

A confidence score is the model's own number, which may be systematically high. A calibrated probability matches observed frequency: among cases predicted 0.8, about 80% are positive. A confidence interval is about a parameter; a credible interval is a posterior belief. 

### **Q81. Compute the softmax probabilities for logits 2.5, 1.0 and 0.0, and again with temperature T = 2; state the margin in each case.** 

[Visualizing machine learning outputs and uncertainty] 

Softmax of 2.5, 1.0, 0.0 gives 0.766, 0.171 and 0.063, a margin of 0.60. At T = 2 the logits halve to 1.25, 0.5, 0, giving 0.568, 0.269 and 0.163, a margin of 0.30. Higher temperature flattens the distribution without changing the ranking. 

**Q82. Distinguish confidence bands from prediction intervals and describe four ways of obtaining prediction intervals.** [Visualizing machine learning outputs and uncertainty] 

A confidence band is about the fitted mean at each x. A prediction interval is about a single new observation, so it is wider, because it adds the residual variance. Four routes: analytic formulas, bootstrap, quantile regression, Bayesian posterior predictive. 

**Q83. At a given x a regression predicts 75; the residual SD is 5 and the SE of the mean prediction is 2. Compute the 95% confidence interval for the mean and the 95% prediction interval for a new case.** [Visualizing machine learning outputs and uncertainty] Mean CI = 75 ± 1.96×2 = 75 ± 3.9, so 71.1 to 78.9. Prediction interval = 75 ± 1.96×√(25+4) = 75 ± 10.6, so 64.4 to 85.6. The prediction interval is wider because a new case carries its own residual. 

**Q84. Explain the differences between SD, SE and confidence intervals as error bars, and why every error bar must be labelled.** [Visualizing machine learning outputs and uncertainty] 

SD bars show the spread of observations, SE bars the uncertainty of a mean, CI bars a range for the parameter. They differ by roughly √n, so an unlabelled bar can be read as any of them. Always label which one, and state n. 

**Q85. Explain the deterministic construal error and how graded error bars, confidence strips and graded forecast bands address it.** [Visualizing machine learning outputs and uncertainty] 

The deterministic construal error is reading a single plotted value as exact. Graded error bars, confidence strips and forecast bands widen the mark to show the range, so the reader sees a distribution rather than a point. 

**Q86. Explain hypothetical outcome plots and when quantile dotplots should be used instead.** [Visualizing machine learning outputs and uncertainty] 

HOPs animate many draws from the predictive distribution, so the spread is seen as motion and probability is grasped. Quantile dotplots are better when exact probabilities must be compared, or when animation is unavailable or distracting. 

**Q87. Explain how histograms, ECDFs and Q-Q plots answer different questions about a predictive distribution or residuals.** [Visualizing machine learning outputs and uncertainty] 

A histogram shows the shape of the distribution. An ECDF shows cumulative probability, so medians and quantiles are read directly. A Q-Q plot compares the distribution with a reference, exposing tails and skew. Different questions, same data. 

### **Q88. Explain frequency framing and quantile dotplots, and convert the statement 'a 65% chance of rain' into a frequency-framed** 

**message.** [Visualizing machine learning outputs and uncertainty] 

Frequency framing replaces a percentage with a count in a group, which people reason about better. A 65% chance of rain becomes: in 100 such days it rains on about 65. A quantile dotplot draws those 100 days as dots. 

**Q89. Define calibration, explain why it is separate from accuracy, and describe how to read a reliability diagram.** [Visualizing machine learning outputs and uncertainty] 

Calibration means predicted probabilities match observed frequencies. It is separate from accuracy, because a model can rank well and still be overconfident. On a reliability diagram, points on the diagonal are calibrated, above are underconfident, below are overconfident. 

### **Q90. Predictions fall into three bins: confidence 0.65 with accuracy 0.60 (n = 250), 0.80 with 0.72 (n = 500) and 0.92 with 0.78 (n = 250).** 

**Compute the ECE, the average confidence and the overall accuracy.** [Visualizing machine learning outputs and uncertainty] 

ECE = 0.25×0.05 + 0.5×0.08 + 0.25×0.14 = 0.0875. Average confidence is 0.79 and overall accuracy 0.705, so the model is overconfident by about 8.75 points. 

**Q91. Compute the Brier score for probabilities 0.7, 0.9, 0.3, 0.5 with outcomes 1, 1, 0, 1 and compare it with always predicting 0.5.** [Visualizing machine learning outputs and uncertainty] 

Brier = (0.09+0.01+0.09+0.25)/4 = 0.11. Always predicting 0.5 gives 0.25. Lower is better, so the model beats the constant by more than half, though it is punished hardest for the confident miss on the third case. 

**Q92. † Explain temperature scaling, Platt scaling and isotonic regression, and why calibration does not improve accuracy; explain why calibration should be checked per class and per group.** [Visualizing machine learning outputs and uncertainty] 

Temperature scaling divides logits by a fitted T, Platt scaling fits a logistic map on the score, isotonic regression fits a monotone step function. All change probabilities without changing the ranking, so accuracy is untouched: calibration fixes the number, not the decision. 

**Q93. Explain how a confusion matrix is read and normalised, and the design guidance for a confusion-matrix view.** [Visualizing machine learning outputs and uncertainty] 

Rows are actual classes and columns predicted, or the reverse, and cells count cases. Normalise by row for recall, by column for precision, by total for overall. Label the axes, sort classes consistently, use one sequential ramp, and print counts in the cells. 

### **Q94. For the matrix (actual rows, predicted columns) Car [45, 5, 0], Bus [10, 30, 10], Truck [0, 5, 45], compute accuracy, per-class** 

**precision and recall and macro-F1.** [Visualizing machine learning outputs and uncertainty] 

Total 150, correct 120, accuracy 0.80. Car precision 45/55 = 0.82, recall 45/50 = 0.90. Bus precision 30/40 = 0.75, recall 30/50 = 0.60. Truck precision 45/55 = 0.82, recall 0.90. Macro-F1 = (0.86+0.67+0.86)/3 = 0.79. 

**Q95. Explain ROC and precision-recall curves, and how an operating point should be chosen and communicated.** [Visualizing machine learning outputs and uncertainty] 

ROC plots true-positive against false-positive rate across thresholds; the PR curve plots precision against recall. ROC hides base-rate problems, so PR is better for rare positives. Choose the operating point from the cost of each error, and state the threshold with the curve. 

**Q96. Distinguish aleatoric and epistemic uncertainty and explain how each should be estimated and shown, including extrapolation** 

**beyond the training data.** [Visualizing machine learning outputs and uncertainty] 

Aleatoric uncertainty is irreducible noise in the data, estimated from repeated observations or a noise model. Epistemic uncertainty is the model's ignorance, estimated by ensembles or Bayesian methods; it grows outside the training range, which is where extrapolation should be flagged. 

**Q97. † Explain Bayesian posteriors, credible intervals and conformal prediction sets as ways of showing model uncertainty.** [Visualizing machine learning outputs and uncertainty] 

A Bayesian posterior gives a distribution over the parameter or the prediction, and a credible interval is a range containing it with stated probability. A conformal prediction set is a set of labels guaranteed to contain the truth at a chosen rate, with no model assumption. 

**Q98. Explain the guidance from Knaflic (Ch 4-5) and Ware (Ch 5) on attention, colour and salience for communicating uncertainty, and how to match the display to the audience.** [Visualizing machine learning outputs and uncertainty] 

Attention is limited, so uncertainty goes on the mark that carries the claim, in a channel that survives greyscale. Knaflic and Ware agree: one focus, colour used sparingly, and the display matched to the audience's numeracy, bands for experts and frequency framing for the public. 

**Q99. † Explain abstention, the coverage-accuracy trade-off and why high-confidence errors deserve special attention; describe a model performance view.** [Visualizing machine learning outputs and uncertainty] 

Abstention lets the model decline when confidence is below a threshold, trading coverage for accuracy. High-confidence errors matter most because they bypass review. A performance view shows accuracy, coverage, calibration and error rate over time, with the threshold marked. 

**Q100. Explain why AI models need to be explained and monitored, with reference to Munzner §1.2.** [Explainable AI visualizations and model monitoring] 

A model's reasoning is invisible, so its outputs cannot be trusted, debugged or defended without explanation, and Munzner 1.2 says the human must judge because the problem is ill-specified. Monitoring keeps that judgement current as data and behaviour change. 

**Q101. Describe the map of XAI methods in terms of scope, model dependence and post-hoc versus intrinsic interpretability, and match user questions to explanation methods.** [Explainable AI visualizations and model monitoring] Scope: local for one prediction, global for the model. Dependence: model-specific or agnostic. Timing: intrinsic (a linear model's coefficients) or post-hoc. Match: why this case (LIME, local SHAP), what matters overall (permutation, mean |SHAP|), what if (counterfactuals). 

**Q102. Distinguish global and local explanations using Munzner's query scopes (identify one, compare some, summarize all).** [Explainable AI visualizations and model monitoring] 

Global explanations summarise the whole model, answering summarize-all. Local explanations answer identify-one, why this case. Compare-some sits between: a few cases explained side by side, which is how a disagreement between similar cases is understood. 

**Q103. Compare coefficient, impurity, permutation and mean |SHAP| importance, and explain how correlated features affect them; explain Wilke's guidance on horizontal bars and error bars for importance charts.** [Explainable AI visualizations and model monitoring] Coefficient: model-specific and signed, breaks under correlation. Impurity: fast, biased to high-cardinality features. Permutation: agnostic, measures accuracy loss, inflated by correlated features. Mean |SHAP|: additive and consistent, but costly. Wilke's guidance is horizontal bars sorted by importance. 

**Q104. A model's baseline accuracy is 0.88. Shuffling each feature gives: tenure 0.74, monthly_charges 0.80, contract_type 0.83, region 0.87, gender 0.88. Compute and rank the permutation importances and interpret the result.** [Explainable AI visualizations and model monitoring] Importance = baseline − shuffled accuracy: tenure 0.14, monthly_charges 0.08, contract_type 0.05, region 0.01, gender 0.00. Ranked in that order, so tenure dominates and gender does nothing; region's 0.01 is within noise. 

**Q105. Explain SHAP: the additive formula, its game-theoretic origin and its properties, and the difference between TreeSHAP and KernelSHAP.** [Explainable AI visualizations and model monitoring] 

SHAP splits a prediction into per-feature contributions that sum to the prediction minus baseline, each feature's average marginal contribution over coalitions. It comes from cooperative game theory, so it is locally accurate, consistent and symmetric. TreeSHAP is exact and fast for trees; KernelSHAP is agnostic but sampled and slow. 

**Q106. A model has v(∅) = 0.20, v({A}) = 0.35, v({B}) = 0.45 and v({A, B}) = 0.70. Compute the Shapley values of A and B and verify local accuracy.** [Explainable AI visualizations and model monitoring] 

φA = ½[(0.35−0.20) + (0.70−0.45)] = 0.20 and φB = ½[(0.45−0.20) + (0.70−0.35)] = 0.30. Sum = 0.50, and v({A,B}) − v(∅) = 0.50, so local accuracy holds. 

**Q107. Describe the waterfall, beeswarm, dependence and bar SHAP plots and how each is read; explain how LIME works and compare it with SHAP.** [Explainable AI visualizations and model monitoring] 

Waterfall: one prediction's contributions from baseline to output. Beeswarm: every case's SHAP values per feature, showing spread and sign. Dependence: SHAP value against feature value, exposing nonlinearity. Bar: mean |SHAP| for global ranking. LIME fits a local surrogate: fast and agnostic, but unstable and not additive. 

**Q108. For f(x₁, x₂) = 4 + x₁ + 3x₁x₂ with three people at x₂ = 0, 1, 2, compute the PDP at x₁ = 0, 1, 2 and the ICE slopes, and explain what the PDP hides.** [Explainable AI visualizations and model monitoring] 

PDP at x1 = 0, 1, 2 averages over x2 and gives 4, 8, 12, a straight line of slope 4. The ICE slopes are 1, 3 and 7, so the effect of x1 depends on x2. The PDP hides that interaction by averaging, which is exactly the structure a decision may need. 

**Q109. Define counterfactual explanations and their desirable properties; for score = −5 + 0.05 × income (₹k) + 0.4 × years, an applicant with income 60 and 2 years is denied - find the single-feature counterfactuals and discuss which is more actionable.** [Explainable AI visualizations and model monitoring] 

Score = −1.2, so denied. Income counterfactual: 0.05×income = 4.2, so income 84, up 24k. Years counterfactual: 0.4×years = 2, so years 5, up 3. The years change is not actionable today, so the income path is the useful one, at a cost the applicant may not be able to pay. 

**Q110. Explain how an AI model-performance dashboard should be designed using overview first, coordinated multiple views and 'eyes beat memory'; compute accuracy, precision, recall and F1 for TP = 50, FP = 25, FN = 50, TN = 875.** [Explainable AI visualizations and model monitoring] 

Overview first with headline metrics, then coordinated views sharing selection, so a segment selected in one panel is highlighted everywhere; eyes beat memory, so the comparison stays visible. TP 50, FP 25, FN 50, TN 875: accuracy 0.925, precision 0.667, recall 0.50, F1 0.571. 

**Q111. † With a historical error rate of 6%, compute the 3σ upper control limits for daily volumes of 500 and 50, and explain why small segments need their own limits; describe data-quality monitoring and model behaviour over time.** [Explainable AI visualizations and model monitoring] 

For p = 0.06, 3σ = 3√(p(1−p)/n). At n = 500, σ = 1.06%, so the limit is 9.2%, 46 errors. At n = 50, σ = 3.36%, so the limit is 16.1%, 8 errors. Small segments need their own limits because their σ is larger, and a shared limit would over-alert or never alert. 

**Q112. Explain the kinds of bias in AI-driven insights (data, model, visualization, interpretation) with an example of each.** [Bias, fairness, drift and responsible AI] 

Data bias: the sample misses a group. Model bias: the fit encodes a spurious pattern. Visualization bias: a truncated axis or a bad ramp misleads. Interpretation bias: the reader takes a correlation as a cause. Each needs its own check. 

**Q113. Explain selection and sampling bias, how selecting on the outcome distorts a relationship, and the visual checks for sampling bias.** [Bias, fairness, drift and responsible AI] 

Selection bias is a sample that is not representative; sampling bias is a process that favours some cases. Selecting on the outcome distorts the relationship, as in survivorship, where only successes are seen. Visual checks: compare the sample's distribution with the population's, and look for missing strata. 

**Q114. Define demographic parity, equal opportunity, equalized odds, predictive parity and group calibration, and explain why they cannot all hold when base rates differ.** [Bias, fairness, drift and responsible AI] 

Demographic parity: equal selection rates. Equal opportunity: equal true-positive rates. Equalized odds: equal TPR and FPR. Predictive parity: equal precision. Group calibration: equal probabilities. They cannot all hold when base rates differ, so fairness requires a stated choice. 

**Q115. Group X: 400 applicants, 200 qualified, 160 approved of whom 140 are qualified. Group Y: 400 applicants, 100 qualified, 60 approved of whom 50 are qualified. Compute selection rate, TPR and FPR for each group, the equal-opportunity gap and the selectionrate ratio.** [Bias, fairness, drift and responsible AI] 

Group X: selection 160/400 = 0.40, TPR 140/200 = 0.70, FPR 20/200 = 0.10. Group Y: selection 60/400 = 0.15, TPR 50/100 = 0.50, FPR 10/300 = 0.03. Equal-opportunity gap 0.20; selection-rate ratio 0.375, below the four-fifths rule. 

**Q116. Explain Simpson's paradox using the kidney-stone data and describe how subgroup comparisons should be designed; explain how group-specific thresholds change error-rate gaps.** [Bias, fairness, drift and responsible AI] 

In the kidney-stone data the pooled treatment looks worse while winning in both size subgroups, because it was given to the harder cases. Compare within subgroups that define the decision, then report the pooled figure with the confound named. Group-specific thresholds change each group's error rates, trading one fairness measure for another. 

**Q117. Distinguish data, concept and label drift and the typical visualization for each; compute the PSI for reference shares 0.5, 0.3, 0.2 and current shares 0.3, 0.3, 0.4.** [Bias, fairness, drift and responsible AI] 

Data drift: the input distribution moves, shown by feature distributions over time. Concept drift: the input-output relation moves, shown by accuracy over time. Label drift: the label distribution moves, shown by class frequencies. PSI = 0.24 here, above 0.2, so the shift is significant. 

**Q118. Baseline accuracy is 0.92 and the latest window shows 0.87. Compute 95% intervals for n = 250 and n = 2,000 and decide whether each is evidence of degradation; explain monitoring with delayed labels and how drift events should be annotated.** [Bias, fairness, drift and responsible AI] 

95% interval = 0.92 ± 1.96√(0.92×0.08/n). At n = 250 that is ±3.4%, so 0.87 lies outside and is evidence of degradation. At n = 2,000 it is ±1.2%, so 0.87 is far outside and is strong evidence. Delayed labels force proxy monitoring, and drift events should be annotated on the timeline. 

**Q119. Explain AI-generated insight errors and hallucinations, multiple comparisons (compute the chance of at least one false finding in 15 tests at 5%), automation bias and the limitations of explainability.** [Bias, fairness, drift and responsible AI] 1 − 0.95^15 = 54% chance of at least one false finding in 15 tests. Automation bias is accepting a machine claim without checking; explainability is limited because an explanation approximates the model rather than proving its reasoning. 

**Q120. Explain the principles of responsible AI-assisted visualization, model cards and datasheets, Wilke's ugly, bad and wrong figures, and how clutter, honest focus of attention and storytelling (Knaflic Ch 3-5, 7) apply to fairness and drift displays.** [Bias, fairness, drift and responsible AI] 

Responsible practice: state the data, the limits and the intended use, keep the human able to check, and avoid claims beyond the data. Model cards and datasheets document this. Wilke's ugly, bad and wrong still apply, and clutter plus a dishonest focus of attention make a chart wrong even when every number is right. 

120 questions · 4 marked † are not covered by the guide’s notes 

