# CityBin-Routing-System
The provided Python script simulates a system for optimizing a trash truck's daily route. It models a city's road network, identifies which trash bins need to be collected based on their fullness, and then calculates the most efficient route using a classic pathfinding algorithm. The overall flow is broken down into four main sections.
import heapq
import math

# --- 1. Data Setup: Define the simulated road network and garage ---
# A simple graph to represent a city's road network.
# Keys are nodes (intersections), values are dictionaries of connected nodes
# and the distance (weight) to them.
road_network = {
    'garage': {'A': 5, 'B': 7},
    'A': {'garage': 5, 'C': 8, 'D': 4},
    'B': {'garage': 7, 'D': 10, 'E': 6},
    'C': {'A': 8, 'F': 3, 'G': 9},
    'D': {'A': 4, 'B': 10, 'F': 5, 'H': 12},
    'E': {'B': 6, 'H': 11, 'I': 13},
    'F': {'C': 3, 'D': 5, 'J': 7},
    'G': {'C': 9, 'K': 2},
    'H': {'D': 12, 'E': 11, 'J': 6, 'L': 8},
    'I': {'E': 13, 'L': 4},
    'J': {'F': 7, 'H': 6},
    'K': {'G': 2},
    'L': {'H': 8, 'I': 4},
}

# Define the GPS coordinates for each node in the simulated road network.
# These are used to map user-input bins to the closest node.
node_locations = {
    'garage': (37.7749, -122.4194),
    'A': (37.7760, -122.4100),
    'B': (37.7700, -122.4200),
    'C': (37.7800, -122.4050),
    'D': (37.7750, -122.4150),
    'E': (37.7680, -122.4250),
    'F': (37.7780, -122.4080),
    'G': (37.7820, -122.4020),
    'H': (37.7720, -122.4220),
    'I': (37.7660, -122.4280),
    'J': (37.7770, -122.4120),
    'K': (37.7830, -122.4000),
    'L': (37.7690, -122.4260),
}

# --- 2. User Input Function ---
def get_user_trash_bin_data():
    """
    Prompts the user for trash bin data as a single block of text and
    returns a dictionary. Handles basic errors for numeric input.
    """
    trash_bins = {}
    print("Please enter the data for each bin in a single block of text.")
    print("Use the format: BinName Latitude Longitude TrashLevel")
    print("Example:\nBin1 37.7755 -122.4110 75\nBin2 37.7705 -122.4215 90\n\nPress Enter twice when you are finished.")
    
    input_lines = []
    while True:
        line = input()
        if not line.strip():
            break
        input_lines.append(line)

    for line in input_lines:
        try:
            user_input = line.strip().split()
            if len(user_input) != 4:
                raise ValueError("Input must have 4 values.")
            
            bin_name = user_input[0]
            lat = float(user_input[1])
            lon = float(user_input[2])
            trash_level = int(user_input[3])

            if not (-90 <= lat <= 90):
                raise ValueError("Latitude must be between -90 and 90.")
            if not (-180 <= lon <= 180):
                raise ValueError("Longitude must be between -180 and 180.")
            if not (0 <= trash_level <= 100):
                raise ValueError("Trash level must be between 0 and 100.")
            
            trash_bins[bin_name] = {'location': (lat, lon), 'trash_level': trash_level}
        except ValueError as e:
            print(f"Skipping line due to invalid input: '{line}' - {e}")

    return trash_bins

# --- 3. Logic Functions ---
def haversine_distance(point1, point2):
    """
    Calculates the distance between two GPS coordinates (lat, lon) using the
    Haversine formula. The result is in kilometers.
    """
    R = 6371  # Earth radius in kilometers

    lat1, lon1 = math.radians(point1[0]), math.radians(point1[1])
    lat2, lon2 = math.radians(point2[0]), math.radians(point2[1])

    delta_lat = lat2 - lat1
    delta_lon = lon2 - lon1

    a = math.sin(delta_lat / 2)**2 + math.cos(lat1) * math.cos(lat2) * math.sin(delta_lon / 2)**2
    c = 2 * math.atan2(math.sqrt(a), math.sqrt(1 - a))

    distance = R * c
    return distance

def find_closest_node(bin_location):
    """
    Finds the closest node (intersection) in the road network to a given GPS location.
    """
    closest_node = None
    min_distance = float('inf')
    
    for node, location in node_locations.items():
        distance = haversine_distance(bin_location, location)
        if distance < min_distance:
            min_distance = distance
            closest_node = node
    return closest_node

def dijkstra(graph, start_node):
    """
    Finds the shortest path from a starting node to all other nodes using
    Dijkstra's algorithm. Returns a dictionary of distances and a dictionary of predecessors.
    """
    distances = {node: float('inf') for node in graph}
    distances[start_node] = 0
    predecessors = {node: None for node in graph}
    pq = [(0, start_node)]  # Priority queue: (distance, node)

    while pq:
        current_distance, current_node = heapq.heappop(pq)

        if current_distance > distances[current_node]:
            continue

        for neighbor, weight in graph[current_node].items():
            distance = current_distance + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                predecessors[neighbor] = current_node
                heapq.heappush(pq, (distance, neighbor))
    
    return distances, predecessors

def get_path(predecessors, target_node):
    """
    Reconstructs the shortest path from the predecessors dictionary.
    """
    path = []
    current_node = target_node
    while current_node is not None:
        path.insert(0, current_node)
        current_node = predecessors[current_node]
    return path

# --- 4. Main Program Execution ---
def plan_daily_route(trash_bins):
    """
    Simulates the daily process of planning the trash truck's route.
    """
    print("\n--- 6:00 AM Daily Check ---")
    
    # Identify bins that need to be collected based on the 60% threshold
    bins_to_collect = {}
    print("Trash Levels at 6:00 AM:")
    for bin_name, bin_data in trash_bins.items():
        print(f"  - {bin_name} at {bin_data['location']}: {bin_data['trash_level']}% full")
        if bin_data['trash_level'] >= 60:
            bins_to_collect[bin_name] = bin_data

    # Check if there are any bins to collect
    if not bins_to_collect:
        print("\nNo bins are at 60% capacity or more. The truck will stay in the garage.")
        return

    # Map bins to the nearest road network node
    bins_on_network = {}
    for bin_name, bin_data in bins_to_collect.items():
        closest_node = find_closest_node(bin_data['location'])
        bins_on_network[bin_name] = closest_node
    
    print("\n--- Route Planning ---")
    print(f"Bins to collect: {list(bins_to_collect.keys())}")
    print("Mapped to road network nodes:", bins_on_network)

    # Initialize route and total distance
    current_node = 'garage'
    total_distance = 0
    route = ['Garage']
    collected_bins = []
    
    # Use a greedy nearest-neighbor approach on the road network
    remaining_bins = list(bins_on_network.keys())
    
    while remaining_bins:
        min_distance = float('inf')
        nearest_bin_name = None
        
        distances, predecessors = dijkstra(road_network, current_node)
        
        for bin_name in remaining_bins:
            target_node = bins_on_network[bin_name]
            distance = distances[target_node]
            if distance < min_distance:
                min_distance = distance
                nearest_bin_name = bin_name
        
        # Add path and distance to the total
        total_distance += min_distance
        
        # Reconstruct path and add to the route
        path = get_path(predecessors, bins_on_network[nearest_bin_name])
        # Add the path, but skip the first node (which is the starting point)
        route.extend(path[1:])
        
        # Update current location and remaining bins
        current_node = bins_on_network[nearest_bin_name]
        remaining_bins.remove(nearest_bin_name)
    
    # Return to the garage
    distances_to_garage, predecessors_to_garage = dijkstra(road_network, current_node)
    distance_to_garage = distances_to_garage['garage']
    total_distance += distance_to_garage
    
    path_to_garage = get_path(predecessors_to_garage, 'garage')
    route.extend(path_to_garage[1:])
    
    # --- 5. Final Output ---
    print("\n--- Final Route and Metrics ---")
    # Clean up the route to show the bin names, not just the nodes
    final_route_display = ['Garage']
    for node in route[1:]:
        is_bin = False
        for bin_name, bin_node in bins_on_network.items():
            if bin_node == node:
                final_route_display.append(f"{bin_name} ({node})")
                is_bin = True
                break
        if not is_bin:
            final_route_display.append(node)

    print("Optimized Route:", " -> ".join(final_route_display))
    print(f"Total distance traveled: {total_distance:.2f} km")
    print("\n")


# Run the main function
if __name__ == '__main__':
    user_trash_bins = get_user_trash_bin_data()
    plan_daily_route(user_trash_bins)
