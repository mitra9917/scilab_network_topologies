# scilab_network_topologies
// HYBRID TOPOLOGY: Star + Hybrid internal edges + Ring + Buses
clear;
clc;

// 1. Topology creation (Star + Hybrid + Ring + Buses)
NameOfNetwork = 'Hybrid_Topology_New_Orientation';
NumberOfNodes = 15; // nodes 1..15

// STAR edges (2..7 -> 1)
StarStarts = [2 3 4 5 6 7];
StarEnds   = [1 1 1 1 1 1];

// HYBRID internal edges
HybridStarts = [2 2 5 6 4 3];
HybridEnds   = [7 5 6 4 3 7];

// RING edges (2->3->4->5->6->7->2)
RingStarts = [2 3 4 5 6 7];
RingEnds   = [3 4 5 6 7 2];

// BUS edges (two edges per bus)
BusStarts = [5 8 7 10 6 12 3 14];
BusEnds   = [8 9 10 11 12 13 14 15];

// Combine all edges (order determines edge indices)
StartNodesOfEdge = [StarStarts, HybridStarts, RingStarts, BusStarts];
EndNodesOfEdge   = [StarEnds,   HybridEnds,   RingEnds,   BusEnds];

// Node coordinates (orientation changed)
XCoordinatesOfNodes = [200 150 150 200 250 250 200 750 800 750 800 750 800 750 800];
YCoordinatesOfNodes = [500 600 400 700 500 300 450 600 600 500 500 400 400 300 300];

// Create the graph
[TopologyGraph] = NL_G_MakeGraph(NameOfNetwork, NumberOfNodes, StartNodesOfEdge, EndNodesOfEdge, XCoordinatesOfNodes, YCoordinatesOfNodes);

// 2. Show the plain graph (window 1)
WindowIndex = 1;
[GraphMain] = NL_G_ShowGraph(TopologyGraph, WindowIndex);

// 3. Colour the RING NODES (window 8)
NodeColor = 5;
BorderThickness = 10;
NodeDiameter = 25;
WindowIndex = 8;

nodes = [2 3 4 5 6 7];
[GraphHighlight, NodeVector] = NL_G_HighlightNodes(TopologyGraph, nodes, NodeColor, BorderThickness, NodeDiameter, WindowIndex);
xtitle("Ring Nodes Highlighted","X-Node","Y-Node");

// 4. Colour the BUS EDGES (window 9)
EdgeColor = 3;
EdgeWidth = 8;
WindowIndex = 9;

edges = [19 20 21 22 23 24 25 26];
[GraphHighlightEdges, EdgeVector] = NL_G_HighlightEdges(TopologyGraph, edges, EdgeColor, EdgeWidth, WindowIndex);
xtitle("Bus Edges Highlighted","X-Node","Y-Node");

// 5. Show node & edge indices (window 4)
WindowIndex = 4;
[GraphIndices] = NL_G_ShowGraphNE(TopologyGraph, WindowIndex);

// 6. Display graph information
[ExtractNode, ExtractEdge] = NL_G_GraphSize(TopologyGraph);
disp('Number of nodes:');
disp(ExtractNode);
disp('Number of edges:');
disp(ExtractEdge);

[e_head,e_tail,e_color,e_width,e_length,e_weight,e_number] = NL_G_EdgeDataFields(TopologyGraph);
disp('Edge heads:');
disp(e_head);
disp('Edge tails:');
disp(e_tail);
