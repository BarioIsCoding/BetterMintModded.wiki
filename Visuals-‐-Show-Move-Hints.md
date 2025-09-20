The "Show Move Hints"ᴮᴹᴹ option, also known as "Show Hints"ᴮᴹ'ᶜᴹ or "Show Arrows", is a multi-purpose, standarized option that exists across all three main Mint extensions that shows the top engine moves. In BetterMint Modded specifically, it can signalize several meanings:

* Intelligent Move - `#ff00ff` (Pink) - Top intelligent move (legit) - *Requires intelligence*
* Best Move (fallback) - `#3f00ff`(Indigo) - Top engine move if intelligence is too low - *Requires intelligence*
* Best Move - `#0080ff` (Blue) - Top engine move 
* Excellent - `#00ff00` (Green) - Good move
* Good - `#81c678` (Light green) - Alternative move
* Decent - `#ffff00` (Yellow) - Fourth move 
* Inaccuracy - `#ff6600` (Orange) - Fifth move
* Error - `#ff0000` (Red) - Not in top list

The intelligent move is recommended - it is usually the most human move and is compatible with Stockfish and Leela (without Maia).
The best move is the best move according to the engine in general.
Other ones are worse than either of them, but may still be selected accordingly in auto-move.

While these are the arrows affected by Show Move Hints, they're not the only ones. **Show Threats** adds additional arrows regardless of whether Show Move Hints is enabled or not; this can cause confusion.

Source:
server.py - 942 to 982:
```python
            # Include analysis arrows with intelligence highlighting
            if analysis.has_analysis():
                candidates = analysis.get_sorted_candidates()
                if candidates and self.settings_manager.get_setting("show-hints", True):
                    
                    colors = [
                        {"color": "#0080ff", "opacity": 0.8},  # Blue - Best
                        {"color": "#00ff00", "opacity": 0.7},  # Green - Good
                        {"color": "#81c678", "opacity": 0.6},  # Orange - Alternative
                        {"color": "#ffff00", "opacity": 0.5},  # Yellow - Fourth
                        {"color": "#ff6600", "opacity": 0.4}   # Red - Fifth
                    ]
                    
                    multipv = self.settings_manager.get_setting("multipv", 3)
                    num_arrows = min(len(candidates), multipv, len(colors))
                    
                    for i in range(num_arrows):
                        candidate = candidates[i]
                        color_info = colors[i]
                        
                        # NEW: Highlight moves differently based on intelligence decision
                        if selected_move and candidate.move == selected_move:
                            if intelligence_decision == "used":
                                # Intelligence was used - magenta highlighting
                                color_info = {"color": "#ff00ff", "opacity": 1.0}
                                server_logger.debug(f"Highlighting intelligence-used move: {candidate.move}")
                            elif intelligence_decision == "avoided":
                                # Intelligence was avoided - orange highlighting
                                color_info = {"color": "#3f00ff", "opacity": 1.0}
                                server_logger.debug(f"Highlighting intelligence-avoided move: {candidate.move}")
                            elif intelligence_decision == "disabled":
                                # Intelligence disabled - standard blue highlighting
                                color_info = {"color": "#0080ff", "opacity": 1.0}
                                server_logger.debug(f"Highlighting engine move (intelligence disabled): {candidate.move}")
                        
                        visual_data["arrows"].append({
                            "from": candidate.from_square,
                            "to": candidate.to_square,
                            "color": color_info["color"],
                            "opacity": color_info["opacity"]
                        })

```