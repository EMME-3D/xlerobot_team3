# Auto-calibrate a single follower arm

```powershell
python -m lerobot.scripts.lerobot_measure_feetech_ranges --port COM4 --robot-id left_follower
```

python -m lerobot.scripts.lerobot_measure_feetech_ranges --port COM7 --robot-id right_follower

python -m lerobot.scripts.lerobot_measure_feetech_ranges --port COM3 --robot-id left_leader

python -m lerobot.scripts.lerobot_measure_feetech_ranges --port COM5 --robot-id right_leader


```powershell
lerobot-record `
    "--robot.type=bi_so101_follower" `
    "--robot.left_arm_port=COM4" `
    "--robot.right_arm_port=COM7" `
    "--robot.id=bimanual_follower" `
    "--robot.cameras={`"left_arm_cam`": {`"type`": `"opencv`", `"index_or_path`": 1, `"width`": 640, `"height`": 480, `"fps`": 30}, `"head_cam`": {`"type`": `"opencv`", `"index_or_path`": 2, `"width`": 640, `"height`": 480, `"fps`": 30}}" `
    "--teleop.type=bi_so101_leader" `
    "--teleop.left_arm_port=COM3" `
    "--teleop.right_arm_port=COM5" `
    "--teleop.id=bimanual_leader" `
    "--dataset.repo_id=jayyucippg/bi-pick-back-1" `
    "--dataset.single_task=grasp the white box and put candy into the box" `
    "--dataset.episode_time_s=60" `
    "--dataset.num_episodes=5" `
    "--display_data=true" `
    "--resume=true"
```


```powershell
lerobot-record `
    "--robot.type=bi_so101_follower" `
    "--robot.left_arm_port=COM4" `
    "--robot.right_arm_port=COM7" `
    "--robot.id=bimanual_follower" `
    "--robot.cameras={`"left_arm_cam`": {`"type`": `"opencv`", `"index_or_path`": 1, `"width`": 640, `"height`": 480, `"fps`": 30}, `"head_cam`": {`"type`": `"opencv`", `"index_or_path`": 2, `"width`": 640, `"height`": 480, `"fps`": 30}}" `
    "--teleop.type=bi_so101_leader" `
    "--teleop.left_arm_port=COM3" `
    "--teleop.right_arm_port=COM5" `
    "--teleop.id=bimanual_leader" `
    "--dataset.repo_id=jayyucippg/bi-pick-back-2" `
    "--dataset.single_task=grasp the white box and put candy into the box" `
    "--dataset.episode_time_s=60" `
    "--dataset.num_episodes=9" `
    "--display_data=true" `
    "--resume=true"
```



### ACT测试

```powershell
lerobot-record `
    "--robot.type=bi_so101_follower" `
    "--robot.left_arm_port=COM4" `
    "--robot.right_arm_port=COM7" `
    "--robot.id=bimanual_follower" `
    "--robot.cameras={`"left_arm_cam`": {`"type`": `"opencv`", `"index_or_path`": 1, `"width`": 640, `"height`": 480, `"fps`": 30}, `"head_cam`": {`"type`": `"opencv`", `"index_or_path`": 2, `"width`": 640, `"height`": 480, `"fps`": 30}}" `
    "--teleop.type=bi_so101_leader" `
    "--teleop.left_arm_port=COM3" `
    "--teleop.right_arm_port=COM5" `
    "--teleop.id=bimanual_leader" `
    "--dataset.repo_id=jayyucippg/eval_act_bi-pick-back-1" `
    "--dataset.single_task=grasp the white box and put candy into the box" `
    "--dataset.episode_time_s=60" `
    "--dataset.num_episodes=10" `
    "--display_data=true" `
    "--policy.path=D:\Codespace\project\lerobot-MakerMods-main\lerobot-MakerMods\outputs\train\act_bi-pick-back-1\checkpoints\020000\pretrained_model"
```

### jayyucippg测试 smol 30
lerobot-record `
    "--robot.type=bi_so101_follower" `
    "--robot.left_arm_port=COM4" `
    "--robot.right_arm_port=COM7" `
    "--robot.id=bimanual_follower" `
    "--robot.cameras={`"left_arm_cam`": {`"type`": `"opencv`", `"index_or_path`": 1, `"width`": 640, `"height`": 480, `"fps`": 30}, `"head_cam`": {`"type`": `"opencv`", `"index_or_path`": 2, `"width`": 640, `"height`": 480, `"fps`": 30}}" `
    "--teleop.type=bi_so101_leader" `
    "--teleop.left_arm_port=COM3" `
    "--teleop.right_arm_port=COM5" `
    "--teleop.id=bimanual_leader" `
    "--dataset.repo_id=jayyucippg/eval_smol_bi-pick-back-2" `
    "--dataset.single_task=grasp the white box and put candy into the box" `
    "--dataset.episode_time_s=60" `
    "--dataset.num_episodes=10" `
    "--display_data=true" `
    "--policy.path=jayyucippg/smolvla_2_cameras" `
    "--rtc.execution_horizon=10 " `
    "--rtc.max_guidance_weight=10.0"



```powershell
lerobot-teleoperate `
    "--robot.type=bi_so101_follower" `
    "--robot.left_arm_port=COM4" `
    "--robot.right_arm_port=COM7" `
    "--robot.id=bimanual_follower" `
    "--robot.cameras={`"left_arm_cam`": {`"type`": `"opencv`", `"index_or_path`": 1, `"width`": 640, `"height`": 480, `"fps`": 30}, `"head_cam`": {`"type`": `"opencv`", `"index_or_path`": 2, `"width`": 640, `"height`": 480, `"fps`": 30}}" `
    "--teleop.type=bi_so101_leader" `
    "--teleop.left_arm_port=COM3" `
    "--teleop.right_arm_port=COM5" `
    "--teleop.id=bimanual_leader" `
    "--display_data=false"
```

```powershell
lerobot-train `
    --policy.path=lerobot/smolvla_base `
    --policy.repo_id=jayyucippg/smolvla_2_cameras `
    --dataset.repo_id=jayyucippg/bi-pick-back-1 `
    --batch_size=64 `
    --steps=20000 `
    --output_dir=outputs/train/smolvla_2_cameras `
    --job_name=smolvla_training_2_cameras `
    --policy.device=cuda `
    --wandb.enable=true
```

act

```powershell
lerobot-train `
    --policy.path=lerobot/act_base `
    --dataset.repo_id=jayyucippg/bi-pick-back-1 `
    --batch_size=32 `
    --steps=20000 `
    --output_dir=outputs/train/act_2_cameras `
    --job_name=act_training_2_cameras `
    --policy.device=cuda `
    --wandb.enable=true
```

```
lerobot-train `
    --dataset.repo_id=jayyucippg/bi-pick-back-1p2-final-4 `
    --policy.type=act `
    --output_dir=outputs/train/act_bi-pick-back-1p2-final `
    --job_name=act_bi-pick-back-final-4 `
    --policy.device=cuda `
    --wandb.enable=true `
    --policy.repo_id=jayyucippg/act_policy-51 `
    --resume=false
```

lerobot-train `
    --dataset.repo_id=jayyucippg/bi-pick-back-1 `
    --policy.path=D:\Codespace\project\lerobot-MakerMods-main\lerobot-MakerMods\outputs\train\act_bi-pick-back-1\checkpoints\020000\pretrained_model `
    --output_dir=outputs/train/act_bi-pick-back-1 `
    --job_name=act_bi-pick-back-1 `
    --policy.device=cuda `
    --wandb.enable=false `
    --policy.repo_id=jayyucippg/act_policy `
    --resume=true



lerobot-edit-dataset `
    --new_repo_id jayyucippg/bi-pick-back-1p2-final `
    --operation.type merge `
    --operation.repo_ids "['jayyucippg/bi-pick-back-1', 'jayyucippg/bi-pick-back-2']" `
    --push_to_hub true

lerobot-edit-dataset `
    --repo_id jayyucippg/bi-pick-back-2 `
    --operation.type delete_episodes `
    --operation.episode_indices "10"

lerobot-edit-dataset `
    --new_repo_id jayyucippg/bi-pick-back-1-new `
    --repo_id jayyucippg/bi-pick-back-1 `
    --operation.type delete_episodes `
    --operation.episode_indices "[0]"