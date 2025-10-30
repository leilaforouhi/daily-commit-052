def average(numbers):
    return sum(numbers) / len(numbers) if numbers else 0

if __name__ == "__main__":
    nums = [4, 8, 15, 16, 23, 42]
    print(f"Average: {average(nums)}")
