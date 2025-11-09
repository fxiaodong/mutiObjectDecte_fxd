# Copyright (c) 2023 CIAM Group
**The code can only be used for non-commercial purposes. Please contact the authors if you want to use this code for business matters.**  
**If this repository is helpful for your research, please cite our paper:<br />**
*"Zhenkun Wang,  Shunyu Yao, Genghui Li, Qingfu Zhang, Multi-objective Combinatorial Optimization Using A Single Deep Reinforcement Learning Model, IEEE Transactions on Cybernetics, in press, 2023."<br />*
**OR**
```
@article{wang2023multiobjective,
  title={Multiobjective Combinatorial Optimization Using a Single Deep Reinforcement Learning Model},
  author={Wang, Zhenkun and Yao, Shunyu and Li, Genghui and Zhang, Qingfu},
  journal={IEEE Transactions on Cybernetics},
  year={2023},
  publisher={IEEE}
}
```
****
小规模试验运行命令：python run.py --problem motsp --graph_size 40 --num_objs 2 --num_weights 101 --mix_objs 0 --batch_size 200 --epoch_size 50000 --n_epochs 50 --lr_model 5e-4 --lr_critic 1e-4 --baseline rollout --num_top 20 --model attention --embedding_dim 128 --hidden_dim 128 --n_encode_layers 3 --log_dir ./logs/motsp_2obj_euclidean_tch/ --output_dir ./models/motsp_2obj_euclidean_tch/ --run_name moram_tch_euclidean --seed 1234 --reference_point 40
复现实现命令：python run.py --problem motsp --graph_size 40 --num_objs 2 --num_weights 101 --mix_objs 0 --batch_size 50 --epoch_size 50000 --n_epochs 50 --lr_model 5e-4 --lr_critic 1e-4 --baseline rollout --num_top 20 --model attention --embedding_dim 128 --hidden_dim 128 --n_encode_layers 3 --log_dir ./logs/motsp_2obj_euclidean_tch/ --output_dir ./models/motsp_2obj_euclidean_tch/ --run_name moram_tch_euclidean --seed 1234 --reference_point 40 --eval_batch_size 200 --val_size 200

This code is heavily based on the [attention-learn-to-route repository](https://github.com/wouterkool/attention-learn-to-route).

Note: All experiments (including training and testing) in this paper are conducted on 1 Tesla V100 GPU, except for MORAM, which is trained in parallel on 2 GPUs due to memory limitation. The statistical unit used for comparing training times is GPU hour.
