// Label in code Objective c
#import <UIKit/UIKit.h>

@interface ViewController : UIViewController

@end
//........................

#import "ViewController.h"

@interface ViewController ()

@end

@implementation ViewController

NSString *firstname = @"Hello World";

- (void)viewDidLoad {
  [super viewDidLoad];

  UILabel *name = [[UILabel alloc]initWithFrame:CGRectMake(50, 50, 200, 30)];

  name.backgroundColor = [UIColor yellowColor];
  // name.text = [NSString stringWithFormat:@"%@",firstname ];
  name.text = @"Welcome";
  name.textColor = [UIColor greenColor];
  name.textAlignment = UITextAlignmentCenter;
  name.font = [UIFont fontWithName:@"Arial Rounded MT Bold" size: 26];
  
  [self.view addSubview:name];
  
}

- (void)didReceiveMemoryWarning {
  [super didReceiveMemoryWarning];
  // Dispose of any resources that can be recreated.
}

@end

