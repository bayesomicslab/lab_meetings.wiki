Textbook: Reinforcement Learning: An Introduction by Sutton and Barto

http://incompleteideas.net/book/the-book-2nd.html
Official book slides: https://drive.google.com/drive/folders/0B3w765rOKuKANmxNbXdwaE1YU1k?resourcekey=0-JZz-noRuJgogNsg1ljgV8w

Emma Brunskill's lectures: https://www.youtube.com/watch?v=WsvFL-LjA6U&list=PLoROMvodv4rN4wG6Nk6sNpTEbuOSosZdX


1. Introduction 									
	1. Reinforcement Learning 							
	2. Examples 								
	3. Elements of Reinforcement Learning 					
	4. Limitations and Scope 						
	5. An Extended Example:	Tic-Tac-Toe 					
	6. Summary 								
	7. Early History of Reinforcement 					
											
2. Multi-armed Bandits 								
	1. a $k$-armed Bandit Problem 					
	2. Action-value Methods 							
	3. The 10-armed Testbed 						
	4. Incremental Implementation 							
	5. Tracking a Nonstationary Problem 					
	6. Optimistic Initial Values 						
	7. Upper-Confidence-Bound Action Selection 						
	8. Gradient Bandit Algorithms 						
	9. Associative Search (Contextual Bandits)						
	10. Summary 								
											
3. Finite Markov Decision Processes 						
	1. The Agent-Environment Interface 						
	2. Goals and Rewards 						
	3. Returns and Episodes 						
	4. Unified Notation for Episodic and Continuing Tasks 		
	5. Policies and Value Functions 					
	6. Optimal Policies and Optimal Value Functions 			
	7. Optimality and Approximation 						
	8. Summary 								
											
4. Dynamic Programming $\mathbf{7	3}$							
	1. Policy Evaluation (Prediction)							
	2. Policy Improvement 							
	3. Policy Iteration 							
	4. Value Iteration 							
	5. Asynchronous Dynamic Programming 						
	6. Generalized Policy Iteration 						
	7. Efficiency of Dynamic Programming 					
	8. Summary 								
											
5. Monte Carlo Methods 							
	1. Monte Carlo Prediction 						
	2. Monte Carlo Estimation of Action Values 			
	3. Monte Carlo Control 						
	4. Monte Carlo Control without Exploring Starts 			
	5. Off-policy Prediction via Importance Sampling 				
	6. Incremental Implementation 							
	7. Off-policy Monte Carlo Control 					
	8. *Discounting-aware Importance Sampling 						
	9. *Per-decision Importance Sampling 						
	10. Summary 								
											
6. Temporal-Difference Learning 								
	1. Td Prediction 							
	2. Advantages of Td Prediction Methods 				
	3. Optimality of $\mathrm{TD}(0)$. 						
	4. Sarsa:	On-policy Td Control 					
	5. Q-learning:	Off-policy Td Control 					
	6. Expected Sarsa 							
	7. Maximization Bias and Double Learning 				
	8. Games, Afterstates, and Other Special Cases 			
	9. Summary 								
											
7. n-step Bootstrapping 								
	1. n-step Td Prediction 						
	2. n-step Sarsa 							
	3. n-step Off-policy Learning 						
	4. *Per-decision Methods with Control Variates 				
	5. Off-policy Learning Without Importance Sampling:	The $n$-step Tree Backup Algorithm
	6. *a Unifying Algorithm:	$n$-step $Q(\sigma)$. 				
	7. Summary 								
											
8. Planning and Learning with Tabular Methods 				
	1. Models and Planning 						
	2. Dyna:	Integrated Planning, Acting, and Learning 			
	3. When the Model Is Wrong 				
	4. Prioritized Sweeping 							
	5. Expected vs. Sample Updates 					
	6. Trajectory Sampling 							
	7. Real-time Dynamic Programming 						
	8. Planning at Decision Time 					
	9. Heuristic Search 							
	10. Rollout Algorithms 							
	11. Monte Carlo Tree Search 					
	12. Summary of the Chapter 					
	13. Summary of Part I:	Dimensions 				
											
											
9. On-policy Prediction with Approximation 						
	1. Value-function Approximation 							
	2. The Prediction Objective (	$\overline{\mathrm{VE}}$	)				
	3. Stochastic-gradient and Semi-gradient Methods 					
	4. Linear Methods 							
	5. Feature Construction for Linear Methods 				
	6. Polynomials 								
	7. Fourier Basis 							
	8. Coarse Coding 							
	9. Tile Coding 							
	10. Radial Basis Functions 						
	11. Selecting Step-Size Parameters Manually 					
	12. Nonlinear Function Approximation:	Artificial Neural Networks 			
	13. Least-Squares Td 							
	14. Memory-based Function Approximation 						
	15. Kernel-based Function Approximation 						
	16. Looking Deeper at On-policy Learning:	Interest and Emphasis 	
	17. Summary 								
											
10. On-policy Control with Approximation 						
	1. Episodic Semi-gradient Control 						
	2. Semi-gradient $n$-step Sarsa 						
	3. Average Reward:	a New Problem Setting for Continuing Tasks 
	4. Deprecating the Discounted Setting 					
	5. Differential Semi-gradient $n$-step Sarsa 					
	6. Summary 								
											
11. *Off-policy Methods with Approximation 						
	1. Semi-gradient Methods 							
	2. Examples of Off-policy Divergence 					
	3. The Deadly Triad 						
	4. Linear Value-function Geometry 						
	5. Gradient Descent in the Bellman Error 			
	6. The Bellman Error is Not Learnable 			
	7. Gradient-Td Methods 							
	8. Emphatic-Td Methods 							
	9. Reducing Variance 							
	10. Summary 								
											
12. Eligibility Traces 								
	1. The $\lambda$-return 							
	2. $TD(\lambda)$. 								
	3. $n$-step Truncated $\lambda$-return Methods 					
	4. Redoing Updates:	Online $\lambda$-return Algorithm 				
	5. TRUe Online Td (	$\lambda$	)				
	6. *Dutch Traces in Monte Carlo Learning 			
	7. $Sarsa(\lambda)$. 								
	8. Variable $\lambda$	and $\gamma$. 					
	9. Off-policy Traces with Control Variates 				
	10. Watkins's $Q(\lambda)$	to Tree-Backup $(\lambda)$. 				
	11. Stable Off-policy Methods with Traces 				
	12. Implementation Issues 							
	13. Conclusions 								
											
13. Policy Gradient Methods 							
	1. Policy Approximation and its Advantages 				
	2. The Policy Gradient Theorem 					
	3. REINFORCE:	Monte Carlo Policy Gradient 				
	4. REINFORCe with Baseline 						
	5. Actor-Critic Methods 							
	6. Policy Gradient for Continuing Problems 				
	7. Policy Parameterization for Continuous Actions 				
	8. Summary 								
											
14. Psychology 									
	1. Prediction and Control 						
	2. Classical Conditioning 							
	3. Blocking and Higher-order Conditioning 					
	4. The Rescorla-Wagner Model 						
	5. The Td Model 						
	6. Td Model Simulations 						
	7. Instrumental Conditioning 							
	8. Delayed Reinforcement 							
	9. Cognitive Maps 							
	10. Habitual and Goal-directed Behavior 					
	11. Summary 								
											
15. Neuroscience 									
	1. Neuroscience Basics 							
	2. Reward Signals, Reinforcement Signals, Values, and Prediction Errors 	
	3. The Reward Prediction Error Hypothesis 				
	4. Dopamine 								
	5. Experimental Support for the Reward Prediction Error Hypothesis 	
	6. Td Error/Dopamine Correspondence 						
	7. Neural Actor-Critic 							
	8. Actor and Critic Learning Rules 				
	9. Hedonistic Neurons 							
	10. Collective Reinforcement Learning 						
	11. Model-based Methods in the Brain 				
	12. Addiction 								
	13. Summary 								
											
16. Applications and Case Studies 						
	1. TD-Gammon 								
	2. Samuel's Checkers Player 						
	3. Watson's Daily-Double Wagering 						
	4. Optimizing Memory Control 						
	5. Human-level Video Game Play 					
	6. Mastering the Game of Go 				
	7. AlphaGo 								
	8. AlphaGo Zero 							
	9. Personalized Web Services 						
	10. Thermal Soaring 							
											
17. Frontiers 									
	1. General Value Functions and Auxiliary Tasks 			
	2. Temporal Abstraction via Options 					
	3. Observations and State 						
	4. Designing Reward Signals 						
	5. Remaining Issues 							
	6. Reinforcement Learning and the Future of Artificial Intelligence 	

